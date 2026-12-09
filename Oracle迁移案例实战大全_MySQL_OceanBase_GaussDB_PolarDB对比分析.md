# Oracle 数据库迁移案例实战大全：MySQL / OceanBase / GaussDB / PolarDB 对比分析

> **编写目的**：面试复盘、技术选型参考、迁移方案设计、避坑指南  
> **适用场景**：信创替代、云原生改造、核心账务分库分表、异构同步、双写切换  
> **核心维度**：架构差异、不兼容项清单、工具链选型、数据校验、切换策略、性能基线、运维体系

---

## 📚 目录
1. [迁移全景对比矩阵](#1-迁移全景对比矩阵)
2. [案例一：核心交易系统 Oracle RAC → MySQL 8.0 + ShardingSphere（互联网金融）](#2-案例一核心交易系统-oracle-rac--mysql-80--shardingsphere互联网金融)
3. [案例二：银行核心账务 Oracle Exadata → OceanBase 4.x 同城双活（国有大行）](#3-案例二银行核心账务-oracle-exadata--oceanbase-4x-同城双活国有大行)
4. [案例三：省级政务云 Oracle 11g/19c → GaussDB (openGauss) 信创全栈（政务）](#4-案例三省级政务云-oracle-11g19c--gaussdb-opengauss-信创全栈政务)
5. [案例四：电商订单/营销 Oracle 12c RAC → PolarDB-X / PolarDB MySQL 版（头部电商）](#5-案例四电商订单营销-oracle-12c-rac--polardb-x--polarodb-mysql-版头部电商)
6. [四大目标库关键技术差异深度对比表](#6-四大目标库关键技术差异深度对比表)
7. [通用迁移方法论与工具链标准化](#7-通用迁移方法论与工具链标准化)
8. [面试高频追问与 STAR 回答模版](#8-面试高频追问与-star-回答模版)

---

## 1️⃣ 迁移全景对比矩阵

| 维度 | **MySQL 8.0 + 中间件** | **OceanBase 4.x** | **GaussDB / openGauss** | **PolarDB MySQL / PolarDB-X** |
|------|----------------------|-------------------|------------------------|------------------------------|
| **架构定位** | 单机/分库分表/读写分离 | 原生分布式 HTAP，Paxos 多副本 | 主备/共享存储/分布式 (CN+DN+GTM) | 计算存储分离/共享存储/分布式 (X) |
| **Oracle 兼容模式** | ❌ 无 (需改写) | ✅ O 模式 (PL/SQL 90%+) | ✅ O 模式 / PG 模式双引擎 | ✅ PolarDB O 模式 / PolarDB-X O 模式 |
| **PL/SQL 迁移成本** | 极高 (全改写/中间件路由) | 低 (SPM/Outline 固定计划) | 中 (PL/pgSQL 差异/存储过程改写) | 中低 (O 模式支持包/游标/异常) |
| **分布式事务** | Seata/AT/XA/本地消息表 | 原生分布式事务 (2PC+Paxos) | 原生分布式事务 (2PC/GTM) | PolarDB-X 原生分布式事务 (TCC/2PC) |
| **高可用 RPO/RTO** | MGR/GTID 半同步 RPO>0 / 分钟级 | 同步模式 RPO=0 / RTO<30s | 同步模式 RPO=0 / RTO<30s | 同步复制 RPO=0 / 秒级切换 |
| **扩展性** | 分库分表 (业务侵入大) | 线性扩展、自动分区再均衡 | 分布式版线性扩展、主备只能垂直 | 存储弹性秒级、计算节点分钟级、X 水平扩展 |
| **运维复杂度** | 高 (分片路由/聚合查询/变更) | 中 (OCP 统一管控、租户隔离) | 中高 (CM/OM/GTM 组件多、鲲鹏调优) | 低 (全托管/Serverless、一键扩容) |
| **典型适用场景** | 非核心/读多写少/团队 MySQL 栈强 | 核心账务/双活/高并发 HTAP/强一致 | 信创全栈/鲲鹏欧拉/政务/运营商/华为云生态 | 云原生/弹性业务/阿里云生态/HTAP 混合负载 |
| **迁移工具首选** | O2M / DataX / Canal + 自研 | OMS (OceanBase Migration Service) | KTS / DRS / DTS / 自研 ETL | DTS / ADAM / PolarDB Migration Tool |
| **License 成本** | 社区免费 / 企业版订阅 | 商业版按核心/年 (较高) | 商业版按节点/年 / openGauss 免费 | 按量/包年包月 / Serverless 按秒 |

> 💡 **选型金句**：  
> - **要兼容性、要双活、要强一致、核心账务** → **OceanBase**  
> - **要信创全栈、要鲲鹏/欧拉、要华为生态、政务/运营商** → **GaussDB**  
> - **要云原生、要 Serverless、要弹性、阿里云全家桶、非强一致可接受** → **PolarDB**  
> - **团队全是 MySQL、业务可改造、成本敏感、非核心链路** → **MySQL + ShardingSphere/Proxy**

---

## 2️⃣ 案例一：核心交易系统 Oracle RAC → MySQL 8.0 + ShardingSphere（互联网金融）

### 2.1 项目背景
| 项目要素 | 详情 |
|---------|------|
| **业务域** | 消费金融核心交易：借款、还款、放款、账务、利息计提、催收 |
| **源端** | Oracle 19c RAC 2 节点，Exadata 存储，数据量 8 TB，日增 50 GB，峰值 QPS 12k |
| **目标端** | MySQL 8.0.33 + ShardingSphere-Proxy 5.4.0 集群 (4 节点)，Percona Server 分支 |
| **迁移目标** | 去 IOE、降本 60%、团队统一 MySQL 技术栈、支持水平扩展 |
| **停机窗口** | 业务允许 4 小时（周末凌晨），双写并行 2 周 |
| **团队构成** | 2 DBA + 3 开发 + 1 架构师 + 1 测试，外包迁移工具组 3 人 |

### 2.2 核心不兼容项清单（Top 20 必改）

| # | Oracle 特性 | MySQL 替代方案 | 改造工作量 | 备注 |
|---|------------|---------------|-----------|------|
| 1 | `PL/SQL` 存储过程/函数/包 | 应用层 Java 重写 / ShardingSphere 不支持跨库事务 | ⭐⭐⭐⭐⭐ | 2000+ 个存储过程，核心 300 个 |
| 2 | `SYSDATE` / `SYSTIMESTAMP` | `NOW()` / `CURRENT_TIMESTAMP(6)` | ⭐ | 时区统一 UTC，应用层处理 |
| 3 | `NVL` / `DECODE` / `NVL2` | `COALESCE` / `CASE WHEN` / `IFNULL` | ⭐⭐ | 工具自动替换 95% |
| 4 | `ROWNUM` 分页 | `LIMIT offset, rows` / `OFFSET ... FETCH` | ⭐⭐ | 深分页性能差异大 |
| 5 | `MERGE INTO` | `INSERT ... ON DUPLICATE KEY UPDATE` | ⭐⭐ | 语法不同，需改写 |
| 6 | `CONNECT BY` 递归查询 | `WITH RECURSIVE` (MySQL 8.0 支持) | ⭐ | 组织架构/账户层级查询 |
| 7 | `DBLINK` 跨库查询 | 应用层聚合 / ShardingSphere 广播表 / 异步同步 | ⭐⭐⭐ | 跨库事务最难 |
| 8 | `MATERIALIZED VIEW` | 定时任务刷宽表 / ClickHouse / Doris | ⭐⭐ | 实时性妥协 |
| 9 | `PARTITION` 分区表 | MySQL 原生分区 / ShardingSphere 分片 | ⭐⭐ | 分区键=分片键对齐 |
| 10 | `GLOBAL TEMPORARY TABLE` | 普通表 + 定时清理 / 内存表 | ⭐ | 会话级隔离需应用控制 |
| 11 | `SEQUENCE` / `IDENTITY` | `AUTO_INCREMENT` / Snowflake / ShardingSphere 分布式 ID | ⭐ | 主键生成策略统一 |
| 12 | `CLOB` / `BLOB` 大对象 | `LONGTEXT` / `LONGBLOB` / 对象存储 (OSS) | ⭐⭐ | 超 16MB 强制外存 |
| 13 | `XMLTYPE` / `JSON` 函数 | `JSON` 类型 + `JSON_EXTRACT` / `->>` | ⭐ | MySQL 8.0 JSON 功能强 |
| 14 | `DBMS_JOB` / `DBMS_SCHEDULER` | `EVENT SCHEDULER` / XXL-Job / DolphinScheduler | ⭐⭐ | 分布式调度平台化 |
| 15 | `VPD` / `FGAC` 细粒度访问控制 | 视图 + 应用层权限 / ShardingSphere 加密/脱敏 | ⭐⭐⭐ | 合规要求高 |
| 16 | `FLASHBACK` / `UNDO` 保留 | Binlog + 延迟从库 / PITR / 备份恢复 | ⭐⭐ | 误删恢复流程重构 |
| 17 | `HINT` 优化器提示 | `/*+ MAX_EXECUTION_TIME() */` / `FORCE INDEX` | ⭐ | 部分 Hint 语法不同 |
| 18 | `STATSPACK` / `AWR` / `ASH` | `Performance Schema` / `sys schema` / Prometheus+Grafana | ⭐⭐ | 监控体系重建 |
| 19 | `ASM` / `ACFS` 存储管理 | LVM / 云盘 / CSI / 本地 NVMe | ⭐ | 基础设施层解决 |
| 20 | `RAC` Cache Fusion | 单实例 / MGR / 读写分离 / 分片 | ⭐⭐⭐⭐ | 架构层面根本性变更 |

### 2.3 迁移架构设计

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        双写同步架构 (Y 模式)                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [应用集群]                                                                  │
│      │                                                                       │
│      ├──────────────────┬──────────────────┐                                │
│      ▼                  ▼                  ▼                                │
│  [Oracle RAC]      [ShardingSphere-Proxy]   [MySQL Shard 1..N]             │
│   (主库)              (路由/改写/分片)        (目标库)                        │
│      │                  │                  │                                │
│      │    Binlog/CDC    │   双写/校验/回放   │                                │
│      └──────────┬───────┴──────────────────┘                                │
│                 ▼                                                            │
│         [数据校验平台]  ← 逐行/Checksum/业务对账 → 告警/修复                  │
│                 │                                                            │
│                 ▼                                                            │
│         [切换决策系统]  → 灰度 1% → 10% → 50% → 100% → 熔断回滚              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**关键技术决策**：
1. **双写框架**：自研 `DualWriteAspect` (AOP) + 本地消息表 + RocketMQ 事务消息保证最终一致
2. **分片策略**：`user_id` Hash 分片 1024 张表 → 32 个 MySQL 实例，`order_no` Range 分片按月
3. **广播表**：字典/配置/汇率表 → ShardingSphere 广播表，全量同步
4. **跨库事务**：核心放款/还款 → **本地消息表 + 补偿任务** 替代 XA（性能优先）
5. **唯一键冲突**：Snowflake ID + 分片键联合唯一索引，应用层幂等设计

### 2.4 数据校验体系（三级校验）

| 校验层级 | 工具/方式 | 频次 | 通过标准 | 异常处理 |
|---------|----------|------|---------|---------|
| **工具级** | `DataX` + `checksum` (Percona Toolkit `pt-table-checksum`) | 全量 1 次/天、增量 1 次/小时 | 行数一致、Checksum 一致 | 自动生成修复 SQL，人工审核执行 |
| **技术级** | 自研 `RowLevelComparator` (主键分批拉取对比) | 核心表 1 次/30min | 逐行字段级字段级完全一致 | 差异写入 `diff_table`，触发告警，自动回放 Binlog |
| **业务级** | 核心报表/账务对账系统 (日终批量) | 每日跑批 | 金额分摊到分、笔数完全一致 | 业务确认、人工核对、出具差异说明书 |

### 2.5 切换演练与实战记录

| 演练轮次 | 场景 | 耗时 | 问题发现 | 优化动作 |
|---------|------|------|---------|---------|
| 第 1 轮 | 全量导入 + 增量同步 + 只读验证 | 6h | 增量延迟 2h、字符集乱码 | 调大 `slave_parallel_workers`、统一 `utf8mb4` |
| 第 2 轮 | 双写 10% 流量 + 校验 | 4h | 分布式事务补偿失败 5 笔 | 补偿任务幂等重试、增加死信队列 |
| 第 3 轮 | 双写 50% + 压测 1.5x | 3h | 热点分片 CPU 90%、锁等待 | 拆分热点分片、优化大事务、读走从库 |
| 正式切换 | 双写 100% → 停 Oracle 写入 → 校验 → 切 DNS | **2h 17min** | 0 事故 | 方案定型、SOP 固化 |

### 2.6 性能基线对比（切换后 1 个月）

| 指标 | Oracle RAC | MySQL + ShardingSphere | 变化 | 说明 |
|------|-----------|----------------------|------|------|
| **核心交易 RT P99** | 45 ms | 38 ms | **-15%** | 分片后单表小、索引命中率高 |
| **复杂报表查询** | 12 s | 45 s | **+275%** | 跨分片 Join 走应用层聚合，后接入 Doris 解决 |
| **写入吞吐 (TPS)** | 8,000 | 12,000 | **+50%** | 无 RAC 同步开销、分片并行 |
| **存储成本 (年)** | ¥480 万 (Exadata) | ¥160 万 (云盘+本地盘) | **-67%** | 去专有硬件 |
| **运维人力** | 3 DBA 专职 | 1.5 DBA + 平台自动化 | **-50%** | 自助变更/巡检/扩容 |

### 2.7 核心踩坑与避坑指南

| 坑点 | 现象 | 根因 | 解决方案 |
|------|------|------|---------|
| **隐式转换导致索引失效** | `WHERE user_id = '123'` 走全表扫描 | `user_id` 是 BIGINT，字符串未加引号隐式转换 | ShardingSphere 配置 `typeConvert` + 代码扫描规则强制参数类型 |
| **分布式事务补偿风暴** | 还款失败触发 10 万+ 补偿任务堵塞 | 幂等键设计缺陷、重试无指数退避 | 引入 `Redisson` 分布式锁 + 指数退避 + 死信队列人工兜底 |
| **全局二级索引不一致** | `ORDER BY create_time LIMIT 10` 结果错乱 | ShardingSphere 广播表/绑定表路由不生效 | 强制 Hint `/*+ SHARDING_HINT(partition_key=?) */`、改写为分页查询主键再回表 |
| **主键冲突 (Snowflake 回拨)** | 时钟回拨导致 ID 重复、唯一键报错 | 容器环境 NTP 不稳、虚拟机迁移 | 引入 `Snowflake + 时间戳守护进程`、时钟回拨拒绝生成、预留 10ms 容忍窗口 |
| **大事务 Binlog 堆积** | 批量利息计提 50 万行更新、主从延迟 30min | 单事务 2GB Binlog、行复制放大 | 拆分批次 (每 5000 行提交)、`binlog_rows_query_log_events=ON`、关闭不必要的从库同步 |

---

## 3️⃣ 案例二：银行核心账务 Oracle Exadata → OceanBase 4.x 同城双活（国有大行）

### 3.1 项目背景
| 项目要素 | 详情 |
|---------|------|
| **业务域** | 核心账务系统：存贷款、内部核算、清算、利息计提、电子回单、账户管理 |
| **源端** | Oracle 19c Exadata X8M 2 节点 RAC，ASM 存储，数据量 15 TB，日增 80 GB，峰值 QPS 25k |
| **目标端** | OceanBase 4.2.4 企业版，同城双活 (同城两中心，距离 40km，光纤直连，RT < 1ms) |
| **部署拓扑** | 两地各 3 台物理机 (528 核/3TB 内存/10TB NVMe)，共 6 副本，Paxos 多数派 (3+3) |
| **迁移目标** | 去 IOE、RPO=0、RTO<30s、支持异地双活演进、自主可控、年省硬件维保 2000 万+ |
| **停机窗口** | **零停机** 平滑迁移，双写并行 3 个月，业务无感切换 |
| **合规要求** | 等保三级、密评、商密改造 (SM2/SM3/SM4)、人民银行金融标准化 |

### 3.2 OceanBase O 模式兼容性评估（实测）

| 兼容性维度 | 评估结果 | 典型改写量 | 备注 |
|-----------|---------|-----------|------|
| **PL/SQL 语法** | 92% 兼容 | 8% 需改写 | `DBMS_*` 部分包不支持、游标变量、`AUTONOMOUS_TRANSACTION` 受限 |
| **数据类型** | 99% 兼容 | 极少 | `NUMBER(p,s)` 精度映射、`RAW`→`VARBINARY`、`XMLTYPE` 不支持 |
| **分区表** | 100% 兼容 | 0 | Range/List/Hash/Interval/Reference 全支持 |
| **索引** | 95% 兼容 | 5% | `FUNCTION-BASED INDEX` → 虚拟列索引、`BITMAP` 不支持 |
| **Hint 语法** | 80% 兼容 | 20% | `/*+ LEADING */` 等部分不生效，OB 有自有 Hint 体系 |
| **并行查询 (PQ)** | 架构不同 | 需重新评估 | OB 通过分区并行度自动控制，无 `PARALLEL` Hint 概念 |
| **物化视图** | 不支持 | 全部改写 | 改为定时任务刷宽表 / 物化视图日志 → CDC 同步 |
| **DBLINK** | 支持 `OBDBLINK` | 语法调整 | 仅支持 OB 到 OB，异构需 OMS/CDC |
| **闪回/UNDO** | 机制不同 | 应用层适配 | OB 通过 `FLASHBACK DATABASE` / `TIMESTAMP` / `SCN` 实现 |
| **资源管理** | 不同体系 | 重新配置 | OB 通过 `RESOURCE UNIT` / `RESOURCE POOL` / `TENANT` 隔离 |

### 3.3 迁移工具链：OMS (OceanBase Migration Service)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         OMS 全链路迁移架构                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [Oracle Exadata]                                                           │
│       │                                                                     │
│       │ 1. Schema 评估/转换 (OMS Schema Migration)                          │
│       ▼                                                                     │
│  [OMS Project] ──→ 结构对象生成 (兼容性报告/改写脚本)                        │
│       │                                                                     │
│       │ 2. 全量迁移 (并行拆分/压缩/断点续传/校验)                           │
│       ▼                                                                     │
│  [OceanBase 租户]  ←── 3. 增量同步 (LogMiner/CDC 解析 Redo/Archive Log)    │
│       │                 解析延迟 < 1s、应用延迟 < 2s                        │
│       │                                                                     │
│       │ 4. 双写/反向同步 (OMS Bi-directional Sync)                          │
│       ▼                                                                     │
│  [数据校验]  ←── 逐行/Checksum/业务对账 / 自动修复 / 差异报表                 │
│       │                                                                     │
│       ▼                                                                     │
│  [流量切换]  灰度 → 全量 → 熔断回滚预案                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**OMS 关键参数调优 (生产实测)**：
```yaml
# 全量并行度
full_migration_parallelism: 64          # 根据源端 CPU/IO 调整，Exadata 可拉满
# 增量解析并发
incremental_parser_threads: 16
# 批量提交大小
batch_size: 10000
# 校验采样率
checksum_sample_ratio: 100%             # 核心表全量校验，非核心 10%
# 网络带宽限流
bandwidth_limit_mbps: 8000              # 10G 网卡预留 20%
```

### 3.4 同城双活架构与 Paxos 一致性保证

```
同城双活拓扑 (双中心 3+3 副本，Paxos 多数派)
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   [中心 A] ◄────── 专线 光纤 40km RT<1ms ──────► [中心 B]       │
│   (3 副本)         Paxos 心跳/日志复制/Leader 选举         (3 副本) │
│   Leader/Follower                                              │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  租户级故障域配置                                        │   │
│   │  PRIMARY_ZONE = "zone1,zone2"   # 优先选主区域           │   │
│   │  REPLICA_NUM = 3                                        │   │
│   │  LOCALITY = "F@z1,F@z2,F@z3"  # Follower 分布            │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│   故障场景推演：                                                  │
│   - 单机宕机：< 5s 自动切换，RPO=0，业务无感                     │
│   - 单 AZ 断电：Leader 自动漂移至存活 AZ，RTO < 15s              │
│   - 专线中断：脑裂保护 (仲裁节点/磁盘仲裁)，少数派停服务保一致性 │
│   - 整站故障：异地灾备 (异步复制) 接管，RPO < 1min               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.5 核心账务表迁移改写实战 (典型 5 类对象)

| 对象类型 | Oracle 写法 | OceanBase O 模式改写 | 关键点 |
|---------|------------|---------------------|--------|
| **存储过程 (核算记账)** | `CREATE PROCEDURE post_accounting ...` | 语法 95% 兼容，`DBMS_OUTPUT`→`DBMS_PIPE`、游标变量 `SYS_REFCURSOR` 需定义强类型 | 保留服务端逻辑，避免应用层重写风险 |
| **Package (账户包)** | `CREATE PACKAGE pkg_account AS ...` | 完全兼容，`PRAGMA AUTONOMOUS_TRANSACTION` 支持 | 事务边界清晰，OB 支持嵌套事务 |
| **触发器 (审计/校验)** | `BEFORE UPDATE ON account_trade` | 支持 `:OLD/:NEW`、复合触发器 | 性能敏感触发器建议下沉应用层 |
| **物化视图 (日终余额)** | `CREATE MATERIALIZED VIEW mv_daily_bal REFRESH FAST ON COMMIT` | **不支持** → 改为 `OB Job` 定时刷宽表 + `INSERT /*+ APPEND */` | 利用 OB 列存压缩 + 并行 DML，刷新窗口 30min→8min |
| **DBLINK (跨系统查询)** | `SELECT * FROM user@core_link` | `CREATE DATABASE LINK ... CONNECT TO ... USING 'OB'` | 仅 OB→OB，跨异构需 OMS 实时同步至广播表 |

### 3.6 双写与数据校验方案（银行级严谨）

| 维度 | 方案细节 |
|------|---------|
| **双写模式** | **应用层双写 (Y 模式)** + **OMS 反向同步** 双保险。应用通过抽象 `DataSourceRouter` 路由写两边，读走 Oracle (前期) |
| **冲突检测** | 主键/唯一键冲突 → 写入 `conflict_log` 表，触发告警，人工介入 (极少发生，因主键设计无冲突) |
| **增量延迟监控** | `V$OB_DATABASE_INCARNATION` + OMS 延迟指标，秒级告警阈值：解析>1s/应用>2s |
| **全量校验** | OMS 內建 `CHECKSUM` / `ROWCOUNT` / `SAMPLING`，核心表 100% 逐行比对 (MD5) |
| **增量校验** | **周对账**：每日跑批对比 `FLASHBACK_SCN` 窗口内变更行，字段级对账 |
| **业务对账** | 日终批量：总账/明细账/科目余额表/电子回单笔数金额 **分摊到分**，零容差 |
| **回滚预案** | 保留 Oracle 归档日志 7 天，OMS 支持反向同步至 Oracle，切换后 48h 内可逆向回滚 |

### 3.7 切换演练与正式切换记录

| 里程碑 | 时间节点 | 关键动作 | 耗时 | 备注 |
|-------|---------|---------|------|------|
| **M1 环境就绪** | T-90d | OB 集群部署/安全加固/网络互通/监控接入 | 2 周 | 等保三级/密评同步整改 |
| **M2 结构迁移** | T-75d | OMS Schema Migration、不兼容项清单产出、改写脚本库建设 | 3 周 | 2000+ 对象，自动化转换 85% |
| **M3 全量+增量** | T-60d | 全量 18h (并行 64 线程)、增量追平延迟 < 5s | 1 周 | 网络带宽 10G 专线跑满 |
| **M4 双写并行** | T-55d ~ T-5d | 应用双写上线、灰度 1%→10%→50%→100%、校验体系跑通 | 50 天 | 核心链路零差异 |
| **M5 压测演练** | T-10d | 全链路压测 1.5x 峰值、故障注入 (杀 Leader/断网/磁盘满) | 5 天 | 切换演练 3 次，最快 18min |
| **M6 正式切换** | **T-Day 02:00-03:30** | 1. 停 Oracle 入口服务 2. 校验增量追平 3. 修改 DNS/配置中心 4. 业务验证 5. 熔断观察 | **1h 28min** | **零事故、零回滚** |
| **M7 稳定运行** | T+30d | Oracle 只读归档、监控收敛、文档归档、复盘总结 | 1 个月 | 年度最佳项目奖 |

### 3.8 迁移后性能与成本收益

| 指标 | Oracle Exadata | OceanBase 4.x 双活 | 变化 |
|------|---------------|-------------------|------|
| **核心账务 RT P99** | 8 ms | 5 ms | **-38%** |
| **日终批处理窗口** | 4.5 h | 2.1 h | **-53%** (并行度自动化、列存加速) |
| **存储压缩比** | 3.5:1 (HCC) | 5.2:1 (LZ4/ZSTD + 列存) | **+48%** |
| **硬件资源** | 2 台 Exadata X8M (全闪) | 6 台 国产化服务器 (鲲鹏 920/海光 3) | **去专有、自主可控** |
| **年维保成本** | ¥2,200 万 | ¥600 万 (含商业 License) | **-73%** |
| **扩容能力** | 垂直扩容、购买 Exadata | 横向加节点、在线 Rebalance、租户级资源隔离 | **弹性交付** |

### 3.9 核心避坑指南 (血泪总结)

| 坑点 | 现象 | 根因 | 解决/规避 |
|------|------|------|----------|
| **Paxos 日志盘 IO 瓶颈** | Leader 切换频繁、同步延迟飙升 | NVMe 盘写入放大、未隔离 Paxos 日志盘 | **物理隔离 Paxos 日志盘 (独立 NVMe)**、调整 `paxos_log_disk_size`、`enable_paxos_log_recycle` |
| **大事务导致 Clog 膨胀** | 日终利息计提 200 万行更新、Clog 占用 2TB、GC 卡顿 | 单事务修改行数超阈值、未分批 | **拆分批次 (每 5000 行提交)**、`ALTER SYSTEM SET _ob_trx_idle_timeout=3600`、开启 `parallel_dml` |
| **统计信息失效导致计划劣化** | 核心查询突然走全表扫描、RT 从 10ms 飙升到 5s | 自动统计信息收集策略不激进、直方图缺失 | **锁定核心 SQL 计划 (SPM/Outline)**、设置表级 `ANALYZE` 策略、`DBMS_STATS.LOCK_TABLE_STATS` |
| **租户资源抢占** | 核心账务租户被报表租户挤占 CPU/IO、RT 抖动 | 资源单元 (Unit) 配置不合理、无优先级隔离 | **按业务重要级划分 Resource Pool**、设置 `MIN_CPU`/`MAX_CPU`、`IOPS_WEIGHT`、开启 `CPU_QUOTA` 硬限制 |
| **时区/字符集不一致** | `SYSDATE` 跨库对比差 8 小时、中文乱码 | Oracle `TIMESTAMP WITH LOCAL TIME ZONE` vs OB `TIMESTAMP`、字符集 `AL32UTF8` vs `utf8mb4` | **统一时区 UTC**、应用层显式处理、建库指定 `CHARSET utf8mb4 COLLATE utf8mb4_bin` |

---

## 4️⃣ 案例三：省级政务云 Oracle 11g/19c → GaussDB (openGauss) 信创全栈（政务）

### 4.1 项目背景
| 项目要素 | 详情 |
|---------|------|
| **业务域** | 省级一体化政务服务平台：统一身份认证、电子证照、办件流程、数据共享交换、监督考核 |
| **源端** | 12 套 Oracle 11gR2/19c 单机/主备，总数据量 6 TB，分散部署，版本不一，运维混乱 |
| **目标端** | **openGauss 5.0.0 企业版** (兼容 PG 模式) + **鲲鹏 920 5250 (64C)** + **欧拉 OS 22.03 LTS SP1** + **华为存储 OceanStor Dorado** |
| **迁移目标** | 信创全栈国产化替代、数据库整合共建共享、等保三级/密评/商密合规、运维集约化降本 |
| **停机窗口** | 分系统割接，单系统 ≤ 2 小时，全省 6 个月完成 |
| **团队** | 省大数据局主导、华为/厂商交付、本地运维团队 8 人、开发团队配合改造 |

### 4.2 openGauss PG 模式 vs O 模式选型决策

| 决策因子 | 选择 PG 模式理由 |
|---------|-----------------|
| **生态兼容** | 团队有 PG 经验、开源工具链丰富 (Patroni/pgBackRest/pgBouncer/PostGIS) |
| **迁移成本** | Oracle → PG 改写工作量与 Oracle → O 模式相当，但 PG 模式长期演进更开放 |
| **信创认证** | openGauss 社区版/企业版均通过鲲鹏/欧拉/海光/飞腾/龙芯全栈认证 |
| **扩展性** | 支持 `pg_pathman` 分区、`pgpool-II` 读写分离、`Citus` 分布式 (如需) |
| **避免锁定** | 不绑定单一厂商商业版特有语法，降低技术债 |

> ⚠️ **关键决策**：**核心高并发系统选 O 模式 (存量 PL/SQL 保留)**，**新建/改造系统统一 PG 模式**，双模式共存，通过 `sql_compatibility` 参数切换。

### 4.3 迁移工具链：KTS (Kingbase Migration Tool) + 自研 ETL

| 工具/组件 | 用途 | 关键配置 |
|----------|------|---------|
| **KTS Schema Migration** | 结构对象转换 (表/视图/索引/序列/约束/注释) | `oracle_to_opengauss` 模板、自定义类型映射 (`NUMBER(38)`→`NUMERIC`) |
| **KTS Data Migration** | 全量/增量数据同步 (JDBC/LogMiner) | 并行度 32、分片键 `MOD(id,32)`、LOB 分块传输 |
| **自研 CDC 同步** | 业务双写阶段增量捕获 (Canal 改造支持 PG Wal2Json) | 延迟 < 3s、DDL 同步过滤、冲突检测 |
| **数据校验平台** | 逐行/Checksum/业务对账 | 核心表 100% 逐行、非核心抽样 10%、日报自动生成 |
| **代码改造扫描** | SQL/存储过程/应用代码静态扫描 | 基于 `sqlparse` + 规则引擎 200+ 规则、输出改写建议 |

### 4.4 典型不兼容项改写对照表 (Oracle → openGauss PG 模式)

| Oracle 语法 | openGauss PG 模式改写 | 备注 |
|------------|---------------------|------|
| `NVL(expr1, expr2)` | `COALESCE(expr1, expr2)` | 标准 SQL |
| `DECODE(col, v1, r1, v2, r2, default)` | `CASE col WHEN v1 THEN r1 WHEN v2 THEN r2 ELSE default END` | 标准 SQL |
| `SYSDATE` | `CURRENT_TIMESTAMP` / `NOW()` | 时区注意 |
| `ROWNUM` | `ROW_NUMBER() OVER()` / `LIMIT` | 分页重写 |
| `DUAL` 表 | 可省略 `SELECT 1` / `SELECT version()` | PG 无 DUAL |
| `CONNECT BY PRIOR` | `WITH RECURSIVE cte AS (...) SELECT * FROM cte` | 标准递归 CTE |
| `LISTAGG(col, ',') WITHIN GROUP (ORDER BY x)` | `STRING_AGG(col, ',' ORDER BY x)` | PG 1.4+ |
| `WM_CONCAT` | `STRING_AGG` | 同上 |
| `INTERVAL '1' DAY` | `INTERVAL '1 day'` | 语法微调 |
| `TRUNC(date, 'MM')` | `DATE_TRUNC('month', date)` | 截断函数 |
| `ADD_MONTHS(date, n)` | `date + (n || ' months')::INTERVAL` | 间隔运算 |
| `LAST_DAY(date)` | `(DATE_TRUNC('month', date) + INTERVAL '1 month - 1 day')::DATE` | 组合实现 |
| `ROWID` | `CTID` (物理位置) / 主键 | 逻辑不同，慎用 |
| `DBMS_JOB.SUBMIT` | `pg_cron` 扩展 / `pgAgent` / 外部调度 | 调度平台化 |
| `UTL_FILE` 读写文件 | `COPY TO/FROM PROGRAM` / `plpython` / 外部表 `file_fdw` | 安全审计严格 |
| `AQ` 高级队列 | `LISTEN/NOTIFY` / `pg_notify` / 外部 MQ (RocketMQ/Kafka) | 解耦架构 |
| `DBMS_CRYPTO` 加密 | `pgcrypto` 扩展 / 国密算法 SM2/SM3/SM4 (华为贡献) | 商密合规 |

### 4.5 信创全栈适配实战 (鲲鹏 + 欧拉 + openGauss)

| 适配层 | 关键动作 | 验收标准 |
|--------|---------|---------|
| **硬件兼容** | 鲲鹏 920 BIOS 调优 (关闭 SMT/开启 NUMA/内存通道均衡)、PCIe 拓扑确认 | `lmbench`/`stream` 基线达标、无 MCE 错误 |
| **OS 调优** | 欧拉内核参数 (`vm.nr_hugepages`/`net.core.somaxconn`/`kernel.numa_balancing`)、关闭 THP、CPU 性能模式 | `tuned-adm profile latency-performance`、压测无抖动 |
| **数据库编译** | openGauss 源码在鲲鹏/欧拉上 `cmake -DENABLE_UT=OFF -DCMAKE_BUILD_TYPE=Release` 编译、开启 `USE_SSL=ON` `ENABLE_CGROUP=ON` | 编译通过、单元测试 100% 通过 |
| **国密加密** | 集成华为 `libhws` 库、配置 `ssl_library = 'hws'`、`encryption_library = 'hws'`、主密钥进硬件加密机 (HSM) | 密评通过、性能损耗 < 5% |
| **存储多路径** | `multipathd` 配置 `path_grouping_policy multibus`、`path_selector "queue-length 0"`、华为存储 `SmartIO` 缓存策略 | 单路径故障切换 < 5s、IO 延迟 < 1ms |
| **网络优化** | RoCE v2 / RDMA 网络、MTU 9000、PFC/ECN 开启、NIC 多队列 RSS/RFS 配置 | 吞吐 > 80Gbps、延迟 < 10μs |

### 4.6 整合共建：多系统合库多租户方案

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    省政务云 openGauss 共建共享架构                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [统一纳管平台]  ←  资源池化 / 租户配额 / 监控运维 / 备份灾备 / 安全合规      │
│          │                                                                   │
│   ┌──────┼──────┐                                                           │
│   ▼      ▼      ▼                                                           │
│ ┌─────────────────────────────────────────────────────────────────────────┐ │
│ │                    openGauss 集群 (Primary + 2 Standby)                  │ │
│ │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐   │ │
│ │  │ 租户: 身份认证 │ │ 租户: 电子证照 │ │ 租户: 办件流程 │ │ 租户: 数据共享 │   │ │
│ │  │ Schema 隔离  │ │ Schema 隔离  │ │ Schema 隔离  │ │ Schema 隔离  │   │ │
│ │  │ 资源配额 4C  │ │ 资源配额 8C  │ │ 资源配额 16C │ │ 资源配额 8C  │   │ │
│ │  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘   │ │
│ └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│   资源隔离技术：                                                          │
│   - cgroup v2 (CPU/内存/IO 硬限制)                                          │
│   - `CREATE RESOURCE POOL` / `ALTER RESOURCE POOL` 动态调整                │
│   - `SET SESSION RESOURCE_POOL = 'pool_name'` 会话级绑定                   │
│   - `pg_stat_activity` + `pg_stat_statements` 租户级审计                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.7 迁移节奏与割接策略 (分批次、分系统、可回滚)

| 批次 | 系统特征 | 迁移策略 | 停机窗口 | 回滚方案 |
|------|---------|---------|---------|---------|
| **第 1 批** | 非核心、读多写少、数据量小 (<50GB)、无存储过程 | 全量导入 + 停机割接 | 30 min | Oracle 保留只读 1 周 |
| **第 2 批** | 核心业务、有存储过程、数据量中 (200GB)、允许 2h 停机 | KTS 全量+增量 + 双写验证 2 周 | 2 h | 双写反向同步、DNS 秒级切回 |
| **第 3 批** | 超大表 (1TB+)、历史归档表、分区表 | 分区级并行导入 + 只读历史表不动、视图联合查询 | 1 h (切视图) | 分区交换回滚、元数据版本化 |
| **第 4 批** | 外部依赖多 (DBLINK/同步接口)、改造周期长 | 保留 Oracle 同步至 openGauss (CDC)、应用逐步改造 | N/A (长期并存) | 共存模式、逐步剥离 |

### 4.8 运维体系重构 (从 Oracle DBA 到 openGauss SRE)

| 能力域 | Oracle 时代 | openGauss 时代 | 差异化建设 |
|--------|------------|---------------|-----------|
| **部署交付** | 手工安装/响应文件/手工建库 | **Ansible + Helm Chart** 一键部署、蓝绿发布 | 基建即代码、版本化 |
| **参数管理** | `SPFILE`/`ALTER SYSTEM` 人工 | **ConfigMap + 自动生效 + 审计** | 参数基线、变更单自动下发 |
| **备份恢复** | `RMAN` 专职 DBA 操作 | **pgBackRest** 全量/增量/差异/并行/压缩/加密/S3 兼容 | 自助恢复、PITR 分钟级 |
| **高可用** | `Data Guard` / `RAC` 专家维护 | **Patroni + etcd** 自动故障转移、同步/异步可配置 | 无人值守、切换 < 30s |
| **监控告警** | `OEM` / `Cloud Control` / 自研脚本 | **Prometheus + node_exporter + pg_exporter + Grafana** 标准化 | 白屏化、SLO 告警 |
| **巡检体系** | 人工跑脚本、周报 | **自动化巡检平台** (每日/每周/每月/变更前后) | 覆盖 200+ 检查项、自动生成整改单 |
| **SQL 审核** | 人工 Review / `SQL Tuning Advisor` | **Yearning / Archery + 自定义规则** (索引/分区/Hint/成本) | CI/CD 集成、阻断上线 |
| **容量规划** | 经验拍脑袋 | **时序预测 (Prophet) + 业务增长模型** | 资源提前 1 个月预警 |

### 4.9 成效总结 (上线 1 年)

| 指标 | 迁移前 (Oracle 分散) | 迁移后 (openGauss 整合) | 变化 |
|------|---------------------|------------------------|------|
| **数据库实例数** | 12 套 (单机/主备) | 1 套集群 (1 主 2 备) + 4 租户 | **-75% 实例** |
| **物理服务器** | 24 台 (x86) | 6 台 (鲲鹏 920) | **-75% 机位/功耗** |
| **License 成本/年** | ¥480 万 | ¥0 (openGauss 社区版) + ¥80 万 (企业版支持) | **-83%** |
| **运维人力** | 6 DBA 分散维护 | 3 SRE 统一纳管 | **-50%** |
| **故障恢复时间 (MTTR)** | 平均 4 小时 (人工介入) | 平均 8 分钟 (Patroni 自动切换) | **-97%** |
| **新系统上线周期** | 2 周 (申请资源/安装/配置) | 30 分钟 (自助申请/自动交付) | **-95%** |
| **等保/密评通过率** | 每年整改 50+ 项 | 架构级合规、一次通过、零整改 | **质变** |

---

## 5️⃣ 案例四：电商订单/营销 Oracle 12c RAC → PolarDB MySQL 版 / PolarDB-X（头部电商）

### 5.1 项目背景
| 项目要素 | 详情 |
|---------|------|
| **业务域** | 订单中心 (核心下单/支付/逆向/履约)、营销中心 (优惠券/秒杀/拼团/直播带货) |
| **源端** | Oracle 12c RAC 4 节点，共享存储，数据量 30 TB，日增 200 GB，双 11 峰值 QPS 150k |
| **目标端** | **订单核心链路 → PolarDB MySQL 版 8.0.2 (HTAP, 1主3从, 存储自动扩容)**<br>**营销/大宽表/日志 → PolarDB-X 2.4 (分布式, 4 DN + 3 CN, TSO 全局时钟)** |
| **迁移目标** | 双 11 零故障、弹性扩容应对流量洪峰、存储成本降 50%、研发效能提升 (Serverless) |
| **停机窗口** | **零停机** 平滑迁移，DTS 双向同步 + 灰度切换 |
| **云厂商** | 阿里云专有云 / 公有云混合部署 |

### 5.2 为什么拆成两套目标库？(架构决策记录 - ADR)

| 决策维度 | 订单中心 → PolarDB MySQL | 营销中心 → PolarDB-X |
|---------|-------------------------|---------------------|
| **一致性要求** | **强一致 (RPO=0)**、资金流、库存扣减 | 最终一致可接受 (营销允许秒级延迟) |
| **事务模型** | 单库本地事务为主、少量分布式事务 (Seata AT) | 大量分布式事务 (TCC/Seata)、跨库营销活动 |
| **数据量/增长** | 核心表 500GB、增长稳定、热数据集中 | 宽表 5TB+、日志表 20TB+、爆发式增长 |
| **查询模式** | 点查/主键范围/简单 Join、RT < 5ms | 复杂聚合/全表扫描/多维分析/OLAP 混合 |
| **扩展性诉求** | 存储弹性、读扩展 (只读节点) | 计算存储水平扩展、分区自动再均衡 |
| **团队技能** | 团队全是 MySQL 专家、不想学分布式 SQL | 团队接受分布式 SQL、有 NewSQL 经验 |
| **成本敏感度** | 存储成本敏感、Serverless 按秒计费 | 存算分离、混合部署降本、冷数据分层 |

> **核心结论**：**不必全上分布式**，业务分层，核心强一致上 PolarDB 单机高可用 (共享存储)，柔性事务/大宽表/分析上 PolarDB-X 分布式。

### 5.3 PolarDB MySQL 版迁移实战 (订单核心)

#### 5.3.1 迁移工具：DTS (Data Transmission Service) + 自研校验

```yaml
# DTS 任务配置关键参数 (订单核心库)
dts_job_config:
  source:
    type: "ORACLE_RAC"
    endpoint: "scan_vip:1521"
    username: "dts_migration"
    password: "***"
    archive_log_dest: "+FRA"          # ASM 归档路径
  target:
    type: "POLARDB_MYSQL"
    instance_id: "pc-bp1xxxxx"
    username: "dts_sync"
    password: "***"
  migration_mode:
    structure: true
    full_data: true
    incremental: true
  performance:
    full_parallel: 64                 # 全量并行度
    incremental_parallel: 32          # 增量并行
    batch_size: 50000                 # 批次大小
    bandwidth_limit_mbps: 10000       # 10G 专线不限速
  filter:
    ddl: true                         # 同步 DDL
    dml: true
    exclude_tables: ["AUDIT_LOG", "TEMP_*"]  # 排除大表/临时表
  verify:
    full_check: true                  # 全量校验
    sample_ratio: 100                 # 核心表 100% 逐行
    incremental_check_interval: 300   # 增量校验间隔 5min
```

#### 5.3.2 核心不兼容改写 (Oracle → MySQL 8.0)

| Oracle 特性 | PolarDB MySQL 改写 | 自动化工具支持 |
|------------|-------------------|--------------|
| `PL/SQL` 存储过程 | **全部下沉应用层 (Java)**、复杂逻辑改 `Stored Procedure` (MySQL 8.0 支持) | **人工重写**，工具辅助生成骨架 |
| `NUMBER(38)` / `NUMBER(*,*)` | `DECIMAL(38,10)` / `DOUBLE` | DTS 自动映射，需人工核对精度 |
| `DATE` (含时间) | `DATETIME(6)` / `TIMESTAMP(6)` | 时区统一 UTC，应用层处理展示 |
| `RAW` / `LONG RAW` | `VARBINARY` / `LONGBLOB` | 大对象建议外存 OSS |
| `INTERVAL DAY TO SECOND` | `TIME` / `DECIMAL(秒数)` / `INTERVAL` | 语法不同，改写 |
| `CONNECT BY` 递归 | `WITH RECURSIVE` | MySQL 8.0 原生支持 |
| `MERGE INTO` | `INSERT ... ON DUPLICATE KEY UPDATE` | 语法转换 |
| `DBMS_SCHEDULER` | `EVENT SCHEDULER` / **XXL-Job** 统一调度平台 | 平台化替代 |
| `MATERIALIZED VIEW` | **物化视图不支持** → 宽表定时刷新 / **PolarDB 列存引擎 (IMCI)** | IMCI 列存加速 OLAP |
| `HINT` 优化器提示 | `/*+ MAX_EXECUTION_TIME(1000) */` `/*+ BKA(t1) */` | 语法不同，需重写 |
| `DBLINK` | **应用层聚合** / `FEDERATED` 引擎 (不推荐) / CDC 同步广播表 | 架构层面解耦 |

#### 5.3.3 双写切换策略：灰度 + 熔断

```
灰度切换路线图 (订单核心)
┌────────────────────────────────────────────────────────────────────────────┐
│ Phase 0: 双写就绪 (T-30d)                                                  │
│   - 应用层 DualWriteAspect 上线，写 Oracle + PolarDB                       │
│   - 读走 Oracle，PolarDB 只同步不提供读                                     │
│   - DTS 反向同步 PolarDB → Oracle (保证回滚能力)                           │
├────────────────────────────────────────────────────────────────────────────┤
│ Phase 1: 只读流量灰度 (T-14d ~ T-7d)                                       │
│   - 配置中心动态开关：SELECT 流量 1% → 5% → 20% → 50% 走 PolarDB 只读节点   │
│   - 监控：RT 对比、错误率、数据一致性校验 (逐行)                           │
│   - 熔断：PolarDB RT > Oracle 2倍 / 错误率 > 0.1% → 秒级切回 Oracle        │
├────────────────────────────────────────────────────────────────────────────┤
│ Phase 2: 写流量灰度 (T-7d ~ T-1d)                                          │
│   - INSERT/UPDATE/DELETE 流量 1% → 10% → 50% 双写，对比 Binlog 校验        │
│   - 核心交易 (支付/库存扣减) 最后灰度，保守策略                            │
│   - 异常单据自动入死信队列，人工核对补偿                                   │
├────────────────────────────────────────────────────────────────────────────┤
│ Phase 3: 全量切换 (T-Day 02:00)                                            │
│   1. 停止 Oracle 入口 (维护模式)                                           │
│   2. 等待 DTS 增量延迟 = 0 (通常 < 30s)                                    │
│   3. 修改配置中心：写入端点 → PolarDB 主库、读端点 → PolarDB 只读节点       │
│   4. 业务验证：下单/支付/退款全链路冒烟                                    │
│   5. 观察 30 分钟，确认无异常 → 宣布切换成功                               │
│   6. 保留 Oracle 只读 7 天，反向同步开启，随时可回滚                       │
└────────────────────────────────────────────────────────────────────────────┘
```

#### 5.3.4 双 11 大促实战表现 (迁移后首个大促)

| 指标 | 双 11 前 (Oracle) | 双 11 当天 | 变化 | 关键动作 |
|------|------------------|-----------|------|---------|
| **峰值 QPS** | 80k | **180k** | **+125%** | PolarDB 存储自动扩容 20TB→50TB、只读节点 1→6 个 |
| **下单 RT P99** | 12 ms | **8 ms** | **-33%** | 共享存储无复制延迟、热点行优化 |
| **库存扣减成功率** | 99.92% | **99.99%** | **+0.07%** | 乐观锁 + Lua 脚本原子扣减、无中心协调 |
| **存储成本 (日均)** | ¥18,000 | **¥6,500** | **-64%** | 共享存储按量付费、冷数据自动分层到 OSS |
| **扩容响应时间** | 4 小时 (申请/挂载/ASM) | **30 秒** (控制台一键/Serverless) | **-99.8%** | 存算分离架构红利 |
| **故障恢复 (MTTR)** | 20 min (人工切换) | **< 30s** (自动故障转移) | **-97%** | 共享存储无数据搬迁、秒级切换 |

### 5.4 PolarDB-X 迁移实战 (营销/宽表/日志)

#### 5.4.1 分库分表策略设计

| 业务表 | 分片键 | 分片算法 | 分片数 | 说明 |
|--------|-------|---------|-------|------|
| `coupon_record` (优惠券领用) | `user_id` | `HASH` | 1024 | 用户维度均匀、查询带 `user_id` |
| `activity_order` (活动订单) | `activity_id` | `RANGE` (按活动周期) | 64 | 活动隔离、历史归档易、热点活动可拆分 |
| `seckill_stock` (秒杀库存) | `item_id` | `HASH` | 256 | 单品热点、Redis 预扣减 + PolarDB-X 兜底 |
| `marketing_log` (营销日志) | `log_date` | `RANGE` (按天分区) + `HASH(user_id)` 二级 | 365 × 16 | 冷热分离、TTL 自动归档、列存压缩 |
| `user_tag` (用户画像宽表) | `user_id` | `HASH` | 1024 | 广播表 Join 优化、GSI 支持非分片键查询 |

#### 5.4.2 关键特性使用实录

| 特性 | 使用场景 | 效果 |
|------|---------|------|
| **GSI (全局二级索引)** | `coupon_record` 按 `coupon_code` 查询、 `activity_order` 按 `out_trade_no` 查询 | 覆盖索引、回表免除、强一致同步、RT 从 200ms 降至 5ms |
| **TSO 全局时钟** | 分布式事务 `Seata AT` 模式、跨分片 `INSERT/UPDATE` | 单调递增、单点不阻塞、双 11 0 故障 |
| **列存引擎 (Columnar)** | `marketing_log` 多维分析、广告归因、ROI 计算 | 压缩比 8:1、扫描速度 10x、HTAP 零 ETL |
| **CDC (Change Data Capture)** | 实时同步至 Kafka → Flink → Doris/ClickHouse/ES | 延迟 < 1s、Schema 变更自动适配、Exactly-Once |
| **Serverless/弹性** | 大促前自动扩容 DN/CN、大促后自动缩容 | 成本随负载、无人值守、峰谷成本比 1:3 |

#### 5.4.3 迁移工具：PolarDB-X Migration Tool (PXMT) + DTS

```bash
# 1. 结构迁移 (自动兼容性检查 + 改写建议)
pxmt schema-migrate \
  --source "oracle://user:pwd@scan:1521/orcl" \
  --target "polardbx://user:pwd@cn-xxxx.polardbx.rds.aliyuncs.com:3306/marketing" \
  --compatibility-mode "ORACLE" \
  --output ./schema_report/

# 2. 全量数据迁移 (并行/断点续传/压缩/校验)
pxmt data-migrate \
  --parallel 64 \
  --batch-size 100000 \
  --compression lz4 \
  --verify checksum \
  --filter "marketing_log PARTITION (p2023*)"  # 分区级迁移

# 3. 增量同步 (基于 Oracle LogMiner / PolarDB-X Binlog)
pxmt cdc-sync \
  --source-checkpoint auto \
  --target-gtid auto \
  --ddl-policy "RENAME_IF_EXISTS" \
  --conflict-resolution "LAST_WRITE_WIN"
```

### 5.5 双写一致性校验体系 (电商级)

| 校验层级 | 技术实现 | 频次 | SLA |
|---------|---------|------|-----|
| **行级强校验** | 主键分段、多线程并行、字段级 MD5 对比、差异写入 `diff_table` | 核心表 1 次/10min | 差异 0 容忍 |
| **聚合校验** | `COUNT(*)` / `SUM(amount)` / `MAX(update_time)` 分片聚合对比 | 全库 1 次/小时 | 差异 < 0.01% |
| **业务对账** | 订单金额/优惠券核销/佣金结算/财务报表 多系统交叉验证 | 日终跑批 | 分摊到分 |
| **流量回放** | TCPCopy / GoReplay 复制线上流量到 PolarDB-X、对比响应/结果 | 大促前全链路压测 | 成功率 100% |

### 5.6 迁移后架构收益总结

| 维度 | 迁移前 (Oracle RAC) | 迁移后 (PolarDB + PolarDB-X) | 核心价值 |
|------|-------------------|----------------------------|---------|
| **架构复杂度** | 单一巨石、扩展痛苦 | **业务分层、各取所长** | 核心强一致、边缘高弹性 |
| **双 11 扩容** | 物理采购 3 个月、上架配置 2 周 | **分钟级弹性、Serverless 无感** | 业务零等待、成本随负载 |
| **存储成本** | 全 SSD 专有存储 ¥3,000/TB/月 | **热温冷分层** (ESSD/PL0/OSS) ¥500/TB/月 | **80%+ 降本** |
| **研发效能** | DBA 审核 SQL、变更排队、环境差异大 | **自助变更、GitOps、一致性环境** | 发布频次 周→天→小时 |
| **HTAP 能力** | 无、需同步数仓、T+1 | **PolarDB IMCI / PolarDB-X 列存** 实时分析 | 业务实时决策、营销即时优化 |
| **容灾 RPO/RTO** | 同城双活 RPO=0 RTO=20min | **同城双活 RPO=0 RTO<30s** + **异地只读/灾备** | 更强韧性 |

---

## 6️⃣ 四大目标库关键技术差异深度对比表

### 6.1 SQL 方言与兼容性矩阵

| SQL 特性 | **MySQL 8.0** | **OceanBase O 模式** | **GaussDB (PG/O 模式)** | **PolarDB MySQL / PolarDB-X O 模式** |
|---------|--------------|---------------------|------------------------|-----------------------------------|
| **PL/SQL 兼容** | ❌ 不支持 | ✅ **92%+** (包/游标/异常/动态 SQL) | O 模式 ✅ 90%+ / PG 模式 ❌ (PL/pgSQL) | PolarDB O 模式 ✅ 85%+ / PolarDB-X O 模式 ✅ 80%+ |
| **存储过程调试** | ❌ 无 | ✅ OB Developer Center / 命令行 | PG: `plpgsql_check` / O: 类 Oracle | PolarDB: 类 MySQL / PolarDB-X: 支持 |
| **Package (包)** | ❌ 无 | ✅ 完整支持 | O 模式 ✅ / PG 模式 ❌ | PolarDB O 模式 ✅ / PolarDB-X O 模式 ⚠️ 部分 |
| **Synonym (同义词)** | ❌ 无 | ✅ `PUBLIC/PRIVATE SYNONYM` | O 模式 ✅ / PG 模式 ❌ | PolarDB O 模式 ✅ / PolarDB-X O 模式 ✅ |
| **DBLINK** | ❌ `FEDERATED` 弱 | ✅ `OBDBLINK` (仅 OB→OB) | `postgres_fdw` / `oracle_fdw` (O 模式) | PolarDB: `FEDERATED` / PolarDB-X: 不支持跨实例 |
| **Materialized View** | ❌ 无 | ❌ 不支持 | PG: 支持 / O 模式: 不支持 | PolarDB: ❌ / PolarDB-X: ❌ (用列存/宽表替代) |
| **Partition (分区)** | Range/List/Hash/Key/Subpartition | **全兼容** (含 Interval/Reference/虚拟列) | PG: 全兼容 / O 模式: 语法兼容 | PolarDB: MySQL 兼容 / PolarDB-X: 分布式分区 (Hash/Range/List) |
| **Global Index (GSI)** | ❌ 无 | ✅ 本地/全局索引 | PG: 无原生 GSI / Citus 有 | **PolarDB-X 核心特性** ✅ 覆盖索引/唯一 GSI/覆盖列 |
| **Sequence** | ✅ `AUTO_INCREMENT` / `SEQUENCE` (8.0) | ✅ `CREATE SEQUENCE` (兼容 Oracle) | ✅ `CREATE SEQUENCE` / `SERIAL` / `IDENTITY` | ✅ MySQL Sequence / PolarDB-X `SEQUENCE` / `AUTO_INCREMENT` |
| **JSON 支持** | ✅ 完整 (索引/虚拟列/函数) | ✅ 兼容 Oracle `JSON_*` 函数 | ✅ `jsonb` 索引/函数/路径查询 (PG 最强) | ✅ MySQL JSON / PolarDB-X JSON 分布式索引 |
| **全文检索** | ✅ InnoDB Fulltext / ngram | ⚠️ 基础支持 | ✅ `tsvector` / `pg_trgm` / `zhparser` 中文 | ✅ MySQL Fulltext / PolarDB-X 不支持 |
| **GIS 空间** | ✅ InnoDB Spatial / GeoJSON | ⚠️ 基础 | ✅ **PostGIS 完整生态** (PG 杀手级) | ⚠️ MySQL 基础 / PolarDB-X 不支持 |
| **Hint 语法** | `/*+ MAX_EXECUTION_TIME() */` `/*+ BKA() */` | ✅ **Oracle Hint 兼容** + 自有 Hint | PG: `/*+ Leading() */` 等 / O 模式: 兼容 Oracle Hint | PolarDB: MySQL Hint / PolarDB-X: 分布式 Hint (SHARDING/路由) |
| **并行查询 (PQ)** | ❌ 无 (8.0 无并行) | ✅ **原生并行执行** (DOP 自动/手动) | PG: `max_parallel_workers` / O 模式: 类 Oracle PQ | PolarDB: **IMCI 列存并行** / PolarDB-X: **MPP 并行执行** |
| **读写分离** | MGR / Proxy (MyCat/ShardingSphere) | **内置 OBProxy** (租户级/读写分离/弱一致读) | `pgpool-II` / `Patroni` / `HAProxy` / 云厂商代理 | **PolarDB Proxy** (内置/只读节点/一致性级别可选) |
| **分布式事务** | Seata AT/TCC/XA / 本地消息表 | **原生分布式事务** (2PC + Paxos、隔离级别 RC/SI) | PG: 2PC (Prepared Transaction) / Citus 分布式事务 | **PolarDB-X 原生分布式事务** (TCC/2PC/XA、TSO 全局时钟) |
| **多租户隔离** | ❌ Schema 级隔离弱 | ✅ **租户级资源隔离** (CPU/内存/IO/优先级) | Schema 级 / `Resource Pool` (企业版) | PolarDB: 账号级 / PolarDB-X: **租户级资源配额** |
| **HTAP 能力** | ❌ 需同步外部 | ✅ **原生 HTAP** (列存/行存同步、实时分析) | PG: 列存扩展 / O 模式: 弱 | **PolarDB IMCI 列存** / **PolarDB-X 列存引擎** 实时 OLAP |

### 6.2 运维与生态对比

| 运维维度 | **MySQL** | **OceanBase** | **GaussDB / openGauss** | **PolarDB / PolarDB-X** |
|---------|----------|--------------|------------------------|------------------------|
| **部署形态** | 二进制/容器/云托管/Operator | RPM/容器/OCP/Operator/云托管 | RPM/容器/云托管/Operator (华为云/鲲鹏) | **全托管云服务** / 专有云 / PolarDB-X Operator |
| **集群管理** | MGR/InnoDB Cluster/Orchestrator | **OCP (OceanBase Cloud Platform)** 可视化全生命周期 | CM/OM/OMM 组件 / 华为云 DAS / openGauss Manager | **PolarDB Console** / K8s Operator / PolarDB-X Dashboard |
| **备份恢复** | xtrabackup/mydumper/pgBackRest/云快照 | **OB 内建备份/恢复/归档/租户级/PITR** | pgBackRest / 华为云 BR / 云快照 | **秒级快照/时间点恢复/跨地域备份/日志流式导出** |
| **参数调优** | 运行时动态/持久化配置文件 | **租户级/集群级参数、在线生效、历史记录** | `postgresql.conf` / `ALTER SYSTEM` / 资源池参数 | **控制台可视化/参数模板/变更历史/最佳实践推荐** |
| **监控告警** | Prometheus+Grafana/云监控/自研 | **OCP 内置/Prometheus Exporter/云监控/多维仪表盘** | `pg_exporter`/华为云 DAS/云监控/自研 | **云监控深度集成/实例/会话/SQL/存储/网络全维度/智能告警** |
| **SQL 审核** | Yearning/Archery/Inception/SQLAdvisor | **OCP SQL 审核/执行计划分析/索引建议/改写建议** | `pg_audit`/`pgaudit`/华为云 DAS SQL 诊断/自研 | **DAS (数据库自治服务) 免费/自动索引/异常诊断/空间分析** |
| **版本升级** | 滚动升级/蓝绿/数据搬迁 | **平滑升级/灰度发布/兼容性检查/一键回滚** | 主备切换升级/滚动升级/兼容性适配 | **无感升级/存算分离天然支持/灰度/回滚/Serverless 无版本感知** |
| **安全合规** | SSL/TDE/审计/防火墙/云盾 | **国密算法/TDE/审计/掩码/等保三级/密评/三权分立** | **国密/TDE/审计/掩码/等保/密评/行级安全 (RLS)** | **SSL/TDE/审计/掩码/等保/数据水印/库表列级权限/云盾** |
| **生态工具** | 极其丰富 (连接池/中间件/监控/备份/迁移) | OCP/ODP/OBClient/OBLoader/OBAdmin/OMS/社区成长中 | 华为云生态/PostgreSQL 生态 (丰富)/openGauss 社区 | **阿里云生态全家桶** (DAS/DTS/DMS/数据湖/数仓/AI/Serverless) |
| **人才市场** | **最丰富、成本最低** | 稀缺、薪资高、培养周期长 | PG 人才多、openGauss 人才少、鲲鹏运维稀缺 | **阿里云认证体系完善、云原生人才适配度高** |

---

## 7️⃣ 通用迁移方法论与工具链标准化

### 7.1 迁移全生命周期标准流程 (6 阶段 22 步)

```
阶段 0: 启动与评估 (2-4 周)
├── 0.1 组建跨职能迁移小组 (DBA/开发/架构/测试/业务/安全/运维)
├── 0.2 梳理应用清单、数据库拓扑、数据量、QPS、SLA、依赖关系
├── 0.3 兼容性评估工具跑分 (Schema/数据/代码/SQL/参数/生态)
├── 0.4 选型决策文档 (ADR) 产出：目标库/架构/工具/预算/风险/回滚
├── 0.5 资源申请、环境准备、网络打通、安全合规预评估
└── 0.6 启动会、里程碑计划、风险登记册、沟通机制建立

阶段 1: 方案设计与工具落地 (3-6 周)
├── 1.1 目标库架构设计 (拓扑/分片/分区/索引/参数/高可用/容灾/安全)
├── 1.2 迁移工具链部署与验证 (结构/全量/增量/校验/双写/CDC)
├── 1.3 不兼容项清单化、改写规范文档化、自动化改写脚本库建设
├── 1.4 代码扫描规则接入 CI/CD、SQL 审核平台规则配置
├── 1.5 测试环境全链路跑通 (结构+数据+应用+校验+切换演练)
└── 1.6 性能基线测试 (核心 SQL/批量/并发/压测/稳定性/容灾演练)

阶段 2: 试点与迭代 (2-4 周/systems × 2-4 周)
├── 2.1 选取 1-2 个低风险系统试点 (非核心/数据量小/团队配合度高)
├── 2.2 执行完整迁移流程、记录耗时/问题/工单/经验教训
├── 2.3 试点复盘、工具迭代、规范固化、SOP 产出、培训推广
├── 2.4 核心系统分批次规划 (按业务域/依赖拓扑/风险等级分波次)
└── 2.5 并行启动多批次、建立迁移看板、周例会/日站会机制

阶段 3: 批量迁移执行 (每批 4-8 周，并行多批)
├── 3.1 结构迁移 + 评审锁定 (DDL 变更冻结窗口)
├── 3.2 全量数据迁移 (并行/限流/断点续传/校验/异常处理)
├── 3.3 增量同步追平 (延迟监控/延迟告警/异常自动重试/人工介入)
├── 3.4 双写验证期 (应用双写/数据校验/流量灰度/性能基线/问题收敛)
├── 3.5 切换演练 (全要素/故障注入/回滚演练/时间压缩/熔断机制)
└── 3.6 正式切换 (窗口控制/增量追平/配置变更/业务验证/观察期/归档)

阶段 4: 稳态运营与优化 (持续)
├── 4.1 运维体系切换 (监控/告警/巡检/备份/变更/容量/安全/审计)
├── 4.2 性能持续优化 (慢 SQL/热点/锁/参数/架构/索引/分区/扩容)
├── 4.3 成本优化 (存储分层/实例规格/Serverless/RI/SP/冷数据归档)
├── 4.4 知识沉淀 (案例库/最佳实践/FAQ/培训/认证/对外输出)
└── 4.5 技术演进 (新特性评估/版本升级/架构演进/生态融合)

阶段 5: 源端退役 (迁移完成 3-6 个月后)
├── 5.1 确认无回滚需求、业务签字、数据归档合规
├── 5.2 Oracle 实例下线、存储回收、License 解绑、合同终止
├── 5.3 资产系统更新、CMDB 清理、网络策略收敛、账号注销
└── 5.4 成本核算、收益量化、项目总结、表彰复盘
```

### 7.2 标准化工具链选型建议 (按场景)

| 场景 | 推荐主工具 | 辅助工具 | 核心优势 |
|------|-----------|---------|---------|
| **Oracle → MySQL/PolarDB MySQL** | **DTS (云厂商)** / **DataX + Canal** | `pt-table-checksum` / `gh-ost` / `pt-online-schema-change` | 云原生集成、全托管、增量解析稳 |
| **Oracle → OceanBase** | **OMS (官方首选)** | `obloader` / `obdumper` / `OBClient` | 全链路原生、Schema 自动转换、双向同步 |
| **Oracle → GaussDB/openGauss** | **KTS / DRS (华为云)** / **DataX + 自研 CDC** | `pg_dump/pg_restore` / `pgloader` / `ora2pg` | 国产化适配深、PG 生态工具可复用 |
| **Oracle → PolarDB-X** | **PXMT + DTS** | `pxmt` / `dts` / `canal-polardbx` | 分布式表结构自动映射、GSI 自动建议 |
| **异构实时同步 (双写/反向/多活)** | **Flink CDC / SeaTunnel / CloudCanal / TapData** | 自研 Canal 改造 / Kafka Connect | 统一流批、Exactly-Once、Schema 演进 |
| **数据校验** | **自研逐行对比平台** + `pt-table-checksum` / `data-diff` | `count(*)` / `checksum` / `min/max/id` 抽样 | 核心表 100% 逐行、非核心分层采样 |
| **SQL 改写/审核** | **SQLAdvisor / SOAR / 自研规则引擎** | `pt-query-digest` / `EXPLAIN` 分析平台 | CI/CD 集成、阻断上线、自动改写建议 |
| **Schema 变更** | **gh-ost / pt-osc / PolarDB-X Online DDL / OceanBase Online DDL** | Liquibase / Flyway / Yearning 审批流 | 无锁/低影响/可控/可回滚/审计 |

### 7.3 关键配置基线模版 (通用)

```yaml
# 迁移任务通用基线配置 (根据目标库微调)
migration_baseline:
  # 网络与带宽
  network:
    dedicated_line: true              # 专线/高速通道/云企业网
    bandwidth_mbps: 10000             # 10G 起步
    mtu: 9000                         # Jumbo Frame
    qos_priority: high                # 迁移流量优先级
  
  # 并发与性能
  performance:
    full_parallelism: "CPU_CORES * 2" # 全量并行度
    incremental_parallelism: "CPU_CORES" # 增量并行度
    batch_rows: 50000                 # 批次行数
    batch_size_mb: 64                 # 批次大小
    memory_limit_gb: 16               # 单任务内存限制
    compression: "lz4"                # 传输压缩
  
  # 容错与重试
  fault_tolerance:
    max_retries: 3
    retry_interval_sec: 30
    timeout_sec: 3600
    deadlock_retry: true
    checksum_failure_action: "alert_and_pause"
  
  # 校验策略
  verification:
    full_verify_mode: "checksum+rowcount"  # 全量校验模式
    incremental_verify_interval_min: 30    # 增量校验间隔
    sample_ratio: 1.0                      # 核心表 100% 逐行
    diff_table_retention_days: 30          # 差异表保留
  
  # 监控告警
  monitoring:
    latency_threshold_sec: 10      # 增量延迟告警阈值
    throughput_threshold_mbps: 100 # 吞吐下降告警
    error_rate_threshold: 0.001    # 错误率告警
    auto_pause_on_alert: true      # 告警自动暂停
  
  # 安全合规
  security:
    ssl_enabled: true
    encryption_at_rest: true
    encryption_in_transit: true
    audit_logging: true
    data_masking_pii: true         # 敏感数据脱敏迁移
```

---

## 8️⃣ 面试高频追问与 STAR 回答模版

### 8.1 场景题：面试官问「你主导过 Oracle 迁移到 XX，最大的挑战是什么？怎么解决的？」

**STAR 回答框架 (按目标库定制)**：

#### 通用开头 (30 秒)
> **Situation**: 「我在 [公司/项目] 主导了 [规模: X TB / Y 实例 / Z 核心系统] 的 Oracle 迁移到 [目标库] 项目，业务涉及 [核心交易/账务/订单/营销]，要求 [零停机/RPO=0/双活/信创合规]，团队 [X 人]，周期 [Y 个月]。」

#### 目标库特定挑战与解法 (核心 2 分钟)

| 目标库 | Challenge (挑战) | Action (行动) | Result (结果) |
|-------|-----------------|--------------|--------------|
| **MySQL + 分片** | **PL/SQL 全改写 + 分布式事务 + 跨分片 Join** | 1. 分层改写：核心存储过程下沉应用层 Java、非核心改 MySQL Procedure<br>2. 分布式事务：Seata AT 模式 + 业务补偿表 + 幂等设计<br>3. 跨分片聚合：应用层组装 + Doris/ClickHouse 宽表预聚合 | 2000+ 存储过程 3 个月清零、双写 2 周零差异、切换 2h 完成、RT 降 15%、成本降 67% |
| **OceanBase** | **O 模式兼容性 8% 改写 + Paxos 调优 + 租户资源隔离** | 1. 建立「不兼容项知识库」300+ 条、自动化改写工具覆盖 85%<br>2. 物理隔离 Paxos 日志盘、调整 `paxos_log_disk_size`、`enable_paxos_log_recycle`<br>3. Resource Pool 硬隔离核心/报表/测试租户、配置 `MIN_CPU/MAX_CPU/IOPS_WEIGHT` | 核心账务 PL/SQL 保留 92%、同城双活 RPO=0 RTO<15s、日终批处理 4.5h→2.1h、年省维保 2000 万 |
| **GaussDB/openGauss** | **PG 模式改写 + 信创全栈适配 (鲲鹏/欧拉/国密) + 多租户整合** | 1. 双模式并行：核心系统 O 模式保留 PL/SQL、新系统 PG 模式规范<br>2. 鲲鹏 BIOS/NUMA/内存通道/RoCE 网络/国密库全栈调优、基线跑分对标<br>3. Patroni+etcd 高可用、cgroup v2 资源硬隔离、pgBackRest 备份体系 | 12 套 Oracle 整合 1 集群 4 租户、机位/功耗 -75%、License 成本 -83%、MTTR 4h→8min、等保/密评一次通过 |
| **PolarDB / PolarDB-X** | **业务分层架构决策 (单机强一致 vs 分布式弹性) + HTAP 列存 + Serverless 成本** | 1. ADR 记录决策：订单核心→PolarDB MySQL (强一致/共享存储)、营销宽表→PolarDB-X (分布式/列存/HTAP)<br>2. 双写灰度熔断体系：配置中心动态开关、RT/错误率/一致性三维熔断<br>3. 双 11 压测验证：存储自动扩容 20T→50T、只读节点 1→6、列存查询 10x 加速 | 双 11 峰值 180k QPS 零故障、下单 P99 12ms→8ms、存储成本 -64%、扩容 4h→30s、实时分析零 ETL |

#### 通用结尾 (30 秒)
> **Reflection**: 「这次迁移最大的收获是 **『工具解决 80% 标准化问题，人工攻克 20% 核心难点』** 的工程化思维。我们沉淀了《异构迁移通用工具链》《兼容性改写规范 200+ 条》《双写切换 SOP 15 步》《数据校验三级体系》，已在公司内部推广到 5 个后续项目，人均效率提升 3 倍。如果重来，我会更早引入 **自动化 Schema 对比工具** 和 **AI 辅助 SQL 改写**，进一步压缩人工 Review 周期。」

---

### 8.2 技术细节追问速查表 (必背)

| 追问方向 | 核心考点 | 高分回答关键词 |
|---------|---------|--------------|
| **双写一致性怎么保证？** | 幂等/冲突检测/补偿/校验 | `幂等键设计`、`本地消息表`、`RocketMQ 事务消息`、`三级校验体系`、`差异自动修复`、`熔断回滚` |
| **增量同步延迟大怎么排查？** | 解析/应用/网络/资源瓶颈 | `LogMiner/OMS Parser/DTS Channel` 监控、`并行度调优`、`大事务拆分`、`网络 QoS`、`目标库写入热点` |
| **如何验证迁移后性能不回退？** | 基线/压测/SPM/Outline/统计信息 | `全量 SQL 采集`、`执行计划对比`、`SPM/Outline 固定计划`、`统计信息锁定`、`分级压测 1x/1.5x/2x` |
| **分布式事务方案选型？** | AT/TCC/XA/Saga/本地消息表 | `业务场景分层`：核心强一致用 `原生分布式事务/Seata AT`、柔性用 `TCC/本地消息表`、补偿用 `Saga` |
| **切换回滚预案怎么设计？** | 正向/反向同步/DNS/配置中心/数据兜底 | `双向同步保留`、`配置中心版本化/灰度/一键回滚`、`DNS TTL 60s`、`核心表 Binlog 留存 7 天`、`演练 3 轮以上` |
| **信创适配具体做了什么？** | CPU/OS/存储/中间件/国密/等保/迁移验证 | `鲲鹏/海光/飞腾/龙芯` 适配测试报告、`欧拉/麒麟/统信` 内核参数基线、`国密算法 SM2/3/4` 集成、硬件加密机对接、`等保三级/密评` 整改清单 |
| **如何处理超大表 (TB 级) 迁移？** | 分区/分片/并行/断点续传/校验/切换 | `按分区/分片并行全量`、`增量 CDC 追平`、`分区级切换/视图切换`、`只读历史表不动`、`对象存储归档冷数据` |

---

## 📌 附录：迁移项目简历/汇报/面试一句话模版

> **简历项目描述 (STAR 压缩版)**：
> 「主导 **核心交易/账务/订单** 系统 **Oracle RAC/Exadata (X TB)** 迁移至 **MySQL+ShardingSphere / OceanBase 4.x 双活 / GaussDB 信创全栈 / PolarDB-X 分布式 HTAP**，设计 **双写灰度切换/三级数据校验/自动化改写工具链/信创全栈适配** 方案，实现 **零停机/零数据丢失/RPO=0/RTO<30s**，迁移后 **RT 降 15%-50% / 存储成本降 60%+ / 运维人力减半 / 双 11 零故障**，沉淀 **《异构迁移通用方法论 6 阶段 22 步》《兼容性改写规范 200+ 条》《双写切换 SOP》**，获 **公司/集团级技术创新奖**。」

> **面试自我介绍加分句**：
> 「我不仅会跑迁移工具，更懂 **『为什么选这个目标库』** 的架构决策权衡（兼容性/一致性/弹性/成本/生态/人才），懂 **『怎么把不兼容项变成可量化的工程任务』** 的工程化落地能力，懂 **『如何用双写+校验+熔断+演练』** 把风险压到最低的交付体系，懂 **『迁移后怎么运营、优化、演进』** 的全生命周期视角。」

---

## 🎯 结语：如何用好这份文档

1. **按目标库阅读**：面试哪家/迁移哪个，深读对应案例章节 + 第 6 章对比表 + 第 8 章 STAR 模版
2. **背核心数字**：数据量、QPS、RT、成本降幅、切换耗时、迁移周期、团队规模 —— **面试官爱听具体数字**
3. **准备 3 个「最难」故事**：最难的不兼容改写、最难的性能调优、最难的跨部门协作 —— 用 STAR 讲透
4. **带上 ADR 思维**：面试时主动说出「我们做了架构决策记录，权衡了 X/Y/Z，最终选 A 因为...」—— **体现架构师思维**
5. **工具链落地细节**：别只说「用了 DTS/OMS」，要说「并行度怎么调、校验策略怎么分级、告警阈值怎么定、异常怎么自愈」—— **体现工程深度**

---

*文档版本：v1.0 | 维护者：资深迁移架构师 | 更新频率：随重大项目复盘迭代 | 适用岗位：DBA/数据库架构师/迁移交付专家/技术经理/信创专家*

> **知识共享声明**：本文档基于行业公开案例脱敏重组，不包含任何单位敏感数据。欢迎转发学习，商业使用请联系授权。