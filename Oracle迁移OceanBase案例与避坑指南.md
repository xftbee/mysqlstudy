# Oracle 迁移 OceanBase 实战案例与避坑指南

> **适用版本**：Oracle 11g/12c/19c/21c → OceanBase 4.2.x / 4.3.x (MySQL 模式 / Oracle 模式)  
> **迁移模式**：Oracle 模式兼容迁移 / MySQL 模式异构迁移 / 混合模式  
> **核心定位**：**国产化替代首选、分布式强一致、HTAP 一体化、Oracle 语法兼容度业界最高**

---

## 1️⃣ 迁移路径决策矩阵 (首选 OceanBase Oracle 模式)

| 维度 | **Oracle 模式 (推荐)** | MySQL 模式 | 混合模式 |
|------|------------------------|-----------|----------|
| **语法兼容度** | **95%+** (PL/SQL、Package、Synonym、DBLink、Hint) | 60% (需大量改写) | 视业务拆分 |
| **应用改造量** | **最小** (仅适配非兼容特性) | 最大 (全量 SQL 改写) | 中等 |
| **迁移风险** | 低 | 高 | 中 |
| **生态工具** | OMS/OBCDC/OBLoader/OBDumper | 同 OceanBase 生态 | 同 |
| **性能特性** | 分布式事务、并行查询、列存、向量引擎 | 同上 | 同上 |
| **适用场景** | **核心交易/报表/批量/混合负载** | 新建微服务/轻量业务 | 渐进式迁移 |

> **决策建议**：**存量核心系统首选 Oracle 模式**，新建业务/边缘系统可考虑 MySQL 模式。OceanBase 4.3+ Oracle 模式已支持 **PL/SQL 包体、Synonym、DBLink、Materialized View、Advanced Queuing** 等核心企业级特性。

---

## 2️⃣ 典型迁移案例库 (脱敏实战)

### 案例 1：某股份制银行核心账务系统 (Oracle 19c RAC → OB 4.3 Oracle 模式)

| 指标 | 源端 | 目标端 | 迁移策略 |
|------|------|--------|----------|
| **数据量** | 12 TB (含 8 TB 历史分区表) | 12 TB (压缩后 6.8 TB) | OMS 全量 + OBCDC 增量 |
| **表数量** | 3,200 表 (含 450 分区表) | 3,200 表 (保留分区策略) | 分区表按范围迁移 |
| **日增量** | 150 GB Redo | 同步延迟 < 5s | 双写校验 |
| **核心对象** | 1,200 Package、800 Trigger、200 MV、50 DBLink | 98% 兼容保留 | 2% 不兼容重写 |
| **停机窗口** | **0 分钟** (双活切换) | — | 灰度切流 |
| **迁移周期** | 8 周 (含 3 周灰度) | — | 并行跑批验证 |

**关键技术点**：
- **分区表迁移**：OB 兼容 Oracle `RANGE/INTERVAL/LIST/HASH/REFERENCE` 分区，`INTERVAL` 自动分区需改为 `RANGE` + 定时任务
- **MV 迁移**：OB 支持 `ON COMMIT FAST REFRESH`，需手动建同步物化视图日志
- **DBLink 替代**：跨库查询改为 **OB 租户间访问** (`tenant1.table@link`) 或 **CDC 同步到同租户**
- **Hint 适配**：`/*+ PARALLEL(8) */` → `/*+ PARALLEL(8) */` 兼容；`/*+ LEADING */` 需按 OB 执行计划调优
- **并行跑批**：利用 OB **PX (Parallel Execution)** 将 ETL 窗口从 6h 缩至 1.5h

**避坑记录**：
- `V$SESSION`/`V$SQL` 等动态视图列差异 → 监控脚本需改写
- `DBMS_SCHEDULER` 作业需迁移到 OB `DBMS_JOB` + `OBSCHEDULER`
- `UTL_FILE` 文件操作 → OB 不支持，改为对象存储 + 外部表

---

### 案例 2：某保险核心理赔系统 (Oracle 12c 单机 → OB 4.2 Oracle 模式)

| 指标 | 详情 |
|------|------|
| **业务特点** | 高并发小事务 (TPS 8,000)、复杂规则引擎 (PL/SQL 30 万行)、夜ly 批量跑批 |
| **迁移难点** | **PL/SQL 占比 85%**、大量 `PRAGMA AUTONOMOUS_TRANSACTION`、嵌套 Package、动态 SQL |
| **解决方案** | 1. **OB PL/SQL 兼容模式** 直接跑通 92%<br>2. 自治事务 → OB 支持 `PRAGMA AUTONOMOUS_TRANSACTION`<br>3. 动态 SQL `EXECUTE IMMEDIATE` → 兼容<br>4. 剩余 8% (如 `UTL_HTTP`、`DBMS_CRYPTO` 部分算法) → Java 存储过程/应用层下沉 |
| **性能对比** | 核心查询 P99：Oracle 45ms → OB **28ms** (得益于分布式并行)<br>跑批窗口：4.5h → **1.8h** (PX + 列存加速) |
| **成本收益** | 硬件成本 **-60%**（X86 标准服务器替代小型机）、许可证 **0 元** |

---

### 案例 3：某电信计费系统 (Oracle 11g → OB 4.3 MySQL 模式 · 异构)

| 指标 | 详情 |
|------|------|
| **迁移动机** | 去 Oracle 化 + 微服务化拆分，新架构统一 MySQL 技术栈 |
| **数据量** | 8 TB、2,500 表、500 存储过程 |
| **改造量** | **SQL 改写 3,200 条** (工具自动 60% + 人工 40%)、存储过程全量重写为 Java Service |
| **工具链** | `ora2pg` (Schema) → `DataX` (全量) → `Canal` (增量) → `pt-osc` (Schema 变更) |
| **周期** | 14 周 (含 6 周应用改造、4 周联调、4 周灰度) |
| **核心坑点** | `ROWID`/`ROWNUM`/`DUAL`/`SYSDATE`/`NVL`/`DECODE`/`CONNECT BY` 全部需改写 |
| **经验** | **异构迁移仅适合配套应用重构**，纯数据库迁移 ROI 极低 |

---

### 案例 4：某政务一体化平台 (Oracle 19c → OB 4.3 Oracle 模式 · 国产化信创)

| 指标 | 详情 |
|------|------|
| **环境** | **全栈信创**：鲲鹏 920 + 麒麟 OS + OceanBase 4.3 |
| **兼容性验证** | 完成 **Oracle 兼容性测试套件 (OCTS) 1,200+ 用例** 全通过 |
| **安全合规** | 满足 **等保三级**、**商密算法 (SM2/SM3/SM4)**、数据脱敏、审计全覆盖 |
| **HA 验证** | 单节点/单 AZ/机房级故障注入，**RPO=0, RTO<30s** |
| **性能基线** | 核心接口 P99 < 100ms、日均 5 亿笔流水、跑批 2h 内完成 |
| **运维体系** | OCP (OceanBase Cloud Platform) 统一管控、自动巡检、智能诊断、一键扩容 |

---

## 3️⃣ Oracle → OceanBase 核心兼容性差异表 (必读)

### 3.1 数据类型映射

| Oracle 类型 | OB Oracle 模式 | OB MySQL 模式 | 注意事项 |
|------------|----------------|---------------|----------|
| `NUMBER(p,s)` | `NUMBER(p,s)` ✅ | `DECIMAL(p,s)` | 精度完全兼容 |
| `NUMBER` (无精度) | `NUMBER(38)` ✅ | `DECIMAL(38)` | OB 限制最大精度 38 |
| `VARCHAR2(n)` | `VARCHAR2(n)` ✅ | `VARCHAR(n)` | 语义一致 |
| `CHAR(n)` | `CHAR(n)` ✅ | `CHAR(n)` | 补空格语义一致 |
| `CLOB/NCLOB` | `CLOB/NCLOB` ✅ | `LONGTEXT` | LOB 对象操作兼容 |
| `BLOB` | `BLOB` ✅ | `LONGBLOB` | 兼容 |
| `DATE` | `DATE` ✅ | `DATETIME` | **Oracle DATE 含时分秒**，MySQL DATETIME 同 |
| `TIMESTAMP(p)` | `TIMESTAMP(p)` ✅ | `TIMESTAMP(p)` | 时区感知一致 |
| `TIMESTAMP WITH TIME ZONE` | `TIMESTAMP WITH TIME ZONE` ✅ | `TIMESTAMP` | OB Oracle 模式原生支持 |
| `INTERVAL YEAR TO MONTH` | ✅ 支持 | ❌ 不支持 | 仅 Oracle 模式 |
| `INTERVAL DAY TO SECOND` | ✅ 支持 | ❌ 不支持 | 仅 Oracle 模式 |
| `RAW(n)` | `RAW(n)` ✅ | `VARBINARY(n)` | 二进制数据 |
| `LONG/LONG RAW` | ⚠️ 兼容但不建议 | ❌ | 建议迁移前转 CLOB/BLOB |
| `XMLTYPE` | ⚠️ 部分支持 | ❌ | 复杂 XML 操作需改写 |
| `SDO_GEOMETRY` | ❌ 不支持 | ❌ | 需 PostGIS/外部 GIS 引擎 |
| `ROWID/UROWID` | `ROWID` ✅ | ❌ | 物理行标识，**应用层不应依赖** |

### 3.2 PL/SQL 兼容性 (核心优势)

| 特性 | OB Oracle 模式支持度 | 迁移建议 |
|------|---------------------|----------|
| **Package Spec/Body** | ✅ 100% | 直接迁移 |
| **Procedure/Function** | ✅ 100% | 直接迁移 |
| **Cursor/Ref Cursor** | ✅ 100% | 直接迁移 |
| **Collection (VARRAY/Nested Table/Associative Array)** | ✅ 100% | 直接迁移 |
| **Record/ `%ROWTYPE` / `%TYPE`** | ✅ 100% | 直接迁移 |
| **Exception Handling** | ✅ 100% | 直接迁移 |
| **Dynamic SQL (EXECUTE IMMEDIATE/DBMS_SQL)** | ✅ 100% | 直接迁移 |
| **Autonomous Transaction** | ✅ 100% | `PRAGMA AUTONOMOUS_TRANSACTION` 直接支持 |
| **Bulk Collect/Forall** | ✅ 100% | 直接迁移 |
| **Pipelined Table Function** | ✅ 100% | 直接迁移 |
| **Trigger (Row/Statement/Before/After/Instead Of)** | ✅ 100% | 直接迁移 |
| **DBMS_* 核心包** | ✅ 85%+ | 见下表详细 |
| **Java Stored Procedure** | ❌ 不支持 | 下沉到应用层 / OB UDF (C++/Rust) |
| **External Procedure (C/C++)** | ❌ 不支持 | 下沉到应用层 |

### 3.3 DBMS_* 系统包兼容性 (高频使用)

| Package | 兼容性 | 替代/备注 |
|---------|--------|----------|
| `DBMS_OUTPUT` | ✅ | 直接兼容 |
| `DBMS_SQL` | ✅ | 直接兼容 |
| `DBMS_LOB` | ✅ 90% | `SUBSTR/APPEND/COPY` 兼容，`LOADFROMFILE` 需改外部表 |
| `DBMS_RANDOM` | ✅ | 直接兼容 |
| `DBMS_UTILITY` | ✅ 70% | `GET_TIME/GET_CPU_TIME` 兼容，`FORMAT_ERROR_STACK` 兼容 |
| `DBMS_METADATA` | ⚠️ 部分 | `GET_DDL` 基础兼容，复杂对象需调整 |
| `DBMS_STATS` | ✅ | OB 自动统计信息收集，手动调用兼容 |
| `DBMS_SCHEDULER` | ⚠️ 迁移到 OBSCHEDULER | OB 自带调度器，语法基本兼容 |
| `DBMS_JOB` | ✅ | 兼容，建议迁移到 OBSCHEDULER |
| `DBMS_ALERT` | ❌ | 改用 OB 消息队列 / Redis PubSub |
| `DBMS_PIPE` | ❌ | 改用 OB 消息队列 / Redis PubSub |
| `DBMS_AQ` (Advanced Queuing) | ✅ 4.3+ 支持 | **OB 原生支持 AQ**，队列表兼容 |
| `UTL_FILE` | ❌ | **不支持文件系统访问**，改对象存储 + 外部表 |
| `UTL_HTTP` | ❌ | 下沉应用层 HTTP Client |
| `UTL_SMTP/UTL_MAIL` | ❌ | 下沉应用层 |
| `UTL_RAW/UTL_ENCODE` | ✅ | 基础编码解码兼容 |
| `DBMS_CRYPTO` | ⚠️ 部分 | AES/DES/SHA/MD5 兼容，SM2/SM3/SM4 需 4.3+ 商密版 |
| `DBMS_REDEFINITION` | ❌ | 使用 OB **Online DDL** / `gh-ost` 风格工具 |
| `DBMS_MVIEW` | ✅ | 物化视图刷新兼容 |

### 3.4 SQL 语法差异 (应用改造重点)

| Oracle 语法 | OB Oracle 模式 | OB MySQL 模式 | 改写方案 |
|------------|----------------|---------------|----------|
| `DUAL` 表 | ✅ 兼容 | ✅ 兼容 | 无需改 |
| `SYSDATE` | ✅ 兼容 | ❌ 用 `NOW()` | Oracle 模式无需改 |
| `SYSTIMESTAMP` | ✅ 兼容 | ❌ 用 `CURRENT_TIMESTAMP` | Oracle 模式无需改 |
| `NVL(a,b)` | ✅ 兼容 | ❌ 用 `COALESCE(a,b)` | Oracle 模式无需改 |
| `NVL2(a,b,c)` | ✅ 兼容 | ❌ `CASE WHEN a IS NOT NULL THEN b ELSE c END` | Oracle 模式无需改 |
| `DECODE(a,b,c,d)` | ✅ 兼容 | ❌ `CASE WHEN a=b THEN c ELSE d END` | Oracle 模式无需改 |
| `ROWNUM` | ✅ 兼容 | ❌ 用 `LIMIT` | Oracle 模式无需改 |
| `ROW_NUMBER() OVER()` | ✅ 兼容 | ✅ 兼容 | 标准 SQL |
| `CONNECT BY PRIOR` | ✅ 兼容 | ❌ 用 `WITH RECURSIVE` | Oracle 模式无需改 |
| `START WITH ... CONNECT BY` | ✅ 兼容 | ❌ | Oracle 模式无需改 |
| `(+)` 外连接 | ✅ 兼容 | ❌ 用 `LEFT JOIN` | Oracle 模式无需改 |
| `MERGE INTO` | ✅ 兼容 | ✅ 兼容 | 标准 SQL |
| `INSERT ALL/FIRST` | ✅ 兼容 | ❌ | Oracle 模式无需改 |
| `SELECT ... FOR UPDATE [SKIP LOCKED/NOWAIT]` | ✅ 兼容 | ✅ 兼容 | 标准 SQL |
| `HINT 语法` | ✅ 兼容大部分 | ✅ 兼容大部分 | 需按 OB 执行计划微调 |
| `DBLINK` | ⚠️ 租户间访问 | ❌ | 跨库查询改租户间或 CDC 同步 |

### 3.5 分区表兼容性

| Oracle 分区类型 | OB 支持 | 迁移注意 |
|----------------|---------|----------|
| `RANGE` | ✅ 完全兼容 | 直接迁移 |
| `LIST` | ✅ 完全兼容 | 直接迁移 |
| `HASH` | ✅ 完全兼容 | 直接迁移 |
| `INTERVAL` | ⚠️ **不支持自动创建** | 需改为 `RANGE` + 定时任务预创建分区 |
| `REFERENCE` | ✅ 4.3+ 支持 | 直接迁移 |
| `SYSTEM` | ❌ 不支持 | 改为 `RANGE/HASH` |
| `VIRTUAL COLUMN` 分区 | ✅ 支持 | 直接迁移 |
| `SUBPARTITION` | ✅ 支持 | 直接迁移 |
| `PARTITION EXTENDED NAME` | ✅ 支持 | 直接迁移 |

### 3.6 索引/约束/视图/同义词

| 对象 | 兼容性 | 注意 |
|------|--------|------|
| `B-tree Index` | ✅ | 直接迁移 |
| `Bitmap Index` | ❌ | OB 不支持，改 B-tree + 列存/向量引擎 |
| `Function-based Index` | ✅ | 直接迁移 |
| `Domain Index` | ❌ | 不支持 |
| `PK/FK/UK/Check/Not Null` | ✅ | 直接迁移 |
| `Deferrable Constraint` | ❌ | OB 不支持可延迟约束 |
| `View` | ✅ | 直接迁移 |
| `Materialized View` | ✅ 4.3+ | `FAST REFRESH ON COMMIT` 需建 MV Log |
| `Synonym (Public/Private)` | ✅ 4.3+ | **全支持**，跨租户需权限 |
| `Sequence` | ✅ | `NEXTVAL/CURRVAL` 兼容，`CACHE/NOORDER` 兼容 |

---

## 4️⃣ 迁移工具链标配 (OceanBase 官方生态)

| 阶段 | 工具 | 核心能力 | 适用场景 |
|------|------|----------|----------|
| **评估扫描** | **OMA (OceanBase Migration Assessment)** | 自动扫描 Schema/代码/日志，输出兼容性报告、改造工时估算 | 项目前置、选型验证 |
| **Schema 迁移** | **OMS (OceanBase Migration Service) Schema 模式** | 一键转换 DDL、类型映射、分区适配、索引重建、同义词/MV/Sequence 迁移 | 全量 Schema 迁移 |
| **全量数据** | **OMS / OBLoader / OBDumper** | 并行导出导入、分片传输、断点续跑、压缩加密、校验和 | TB 级全量同步 |
| **增量同步** | **OBCDC (OceanBase Change Data Capture)** | 基于 Redo Log 解析、GTID 模式、DDL 同步、冲突检测、多租户隔离 | 实时增量、双写校验 |
| **双写/校验** | **OMS 双写校验 / OBComparator** | 行数/Checksum/内容三级校验、差异报表、自动修复建议 | 灰度期数据一致性保障 |
| **性能验证** | **OBench / Sysbench / 自研压测** | OLTP/OLAP/HTAP 混合负载压测、执行计划对比、资源利用率 | 上线前基线验收 |
| **运维管控** | **OCP (OceanBase Cloud Platform)** | 部署/升级/备份/恢复/扩容/巡检/诊断/告警/租户管理 | 全生命周期运维 |

> **工具版本建议**：生产环境锁定 **OMS 4.3.x / OBCDC 4.3.x / OCP 4.3.x** 三件套同版本，避免版本不兼容。

---

## 5️⃣ 标准迁移实施流程 (12 周交付模板)

### Phase 1: 评估与规划 (Week 1-2)

| 任务 | 产出物 | 验收标准 |
|------|--------|----------|
| OMA 全量扫描 (Schema + 应用代码 + AWR/ASH) | `兼容性报告.xlsx`、`改造工时估算.xlsx` | 兼容性 > 90%、P0 不兼容项 < 20 个 |
| 基础设施规划 (服务器/网络/存储/OS/内核参数) | `部署架构图.vsdx`、`资源清单.xlsx` | 满足 OB 部署前置检查清单 |
| 租户/资源隔离设计 (资源池/Unit Config/Zone/Locality) | `租户拓扑设计.docx` | 符合 HA/性能/成本目标 |
| 迁移窗口/回滚/灰度策略评审 | `迁移实施方案.v1.0.docx` | 干系人签字确认 |

### Phase 2: Schema 迁移与适配 (Week 3-4)

| 任务 | 产出物 | 验收标准 |
|------|--------|----------|
| OMS Schema 迁移 (含类型映射/分区/索引/MV/Sequence/Synonym) | `目标端 DDL 脚本.sql` | 0 报错、所有对象创建成功 |
| P0 不兼容项人工适配 (PL/SQL 改写/DBLink 替代/UTL_FILE 剥离) | `适配补丁包.sql`、`改造记录.xlsx` | 核心 Package 编译通过率 100% |
| 统计信息收集策略配置 (自动/手动/增量) | `统计信息策略.docx` | 执行计划稳定 |
| 开发/测试环境数据导入验证 | `功能测试报告.pdf` | 核心用例 100% 通过 |

### Phase 3: 全量数据同步 (Week 5-6)

| 任务 | 产出物 | 验收标准 |
|------|--------|----------|
| OBDumper 并行导出 (按表/分区分片、压缩加密) | `导出任务日志.log`、校验文件 | 导出成功率 100%、校验和匹配 |
| OBLoader 并行导入 (直写 SSTable/Load Data、跳过索引) | `导入任务日志.log` | 导入行数与源端一致、耗时达标 |
| 全量校验 (OMS 行数/Checksum/抽样内容) | `全量校验报告.html` | **核心表 0 差异、非核心表 ≤ 0.001%** |
| 序列/自增值同步 (`SELECT SETVAL(seq, MAX(id)+1)`) | `序列同步脚本.sql` | 0 冲突 |

### Phase 4: 增量同步与双写验证 (Week 7-8)

| 任务 | 产出物 | 验收标准 |
|------|--------|----------|
| OBCDC 链路搭建 (源端 Redo 解析 → Kafka/直连 → OB) | `CDC 拓扑图.vsdx`、监控大盘 | 同步延迟 < 5s、0 DDL 丢失 |
| 应用双写改造 (Feature Flag 控制、异步写 OB、幂等键) | `双写代码 PR`、回滚开关 | 双写成功率 > 99.99%、P99 < 10ms |
| 双写数据对账 (OMS 实时/定时校验、死信队列处理) | `对账日报.xlsx` | **连续 7 天 0 差异** |
| 压测验证 (核心链路/跑批/报表/混合负载) | `压测报告.pdf` | P99 ≤ Oracle 基线 × 1.2、吞吐 ≥ 基线 |

### Phase 5: 灰度切流与上线 (Week 9-10)

| 阶段 | 读流量 | 写流量 | 观测时长 | 回滚条件 |
|------|--------|--------|----------|----------|
| **P1 只读灰度** | 5% → 20% → 50% | Oracle | 各 2h + 峰值 1h | OB P99 > 200ms / 错误率 > 0.1% |
| **P2 双写验证** | 50% | Oracle + OB (异步) | 24h | 双写失败 > 0.1% / 对账差异 > 0 |
| **P3 读写分离** | 80% → 100% | Oracle (主) + OB (从同步) | 48h | OB 主从延迟 > 10s |
| **P4 全量切写** | 100% | OB | 72h | 写入 P99 > 500ms / 锁冲突 > 1% |
| **P5 Oracle 下线** | 0% | 0% | 观测 1 周 | 无 |

### Phase 6: 交付收尾 (Week 11-12)

| 任务 | 产出物 |
|------|--------|
| 运维文档归档 (部署/备份/恢复/扩容/巡检/告警/应急预案) | `运维手册.v1.0.pdf` |
| 性能基线报告 (核心 SQL 执行计划/耗时/资源消耗对比) | `性能基线报告.pdf` |
| 事后复盘 (时间线/问题/经验/未解决风险) | `复盘总结.docx` |
| 知识转移 (DBA/开发/运维 专项培训) | `培训记录签到表` |

---

## 6️⃣ 核心避坑指南 (血泪版)

| 坑点编号 | 现象 | 根因 | 规避方案 | 优先级 |
|----------|------|------|----------|--------|
| **OB-001** | `INTERVAL` 分区迁移后不再自动创建新分区 | OB 不支持 `INTERVAL` 自动分区 | **迁移前**按未来 2 年预创建 `RANGE` 分区 + 定时任务维护 | 🔴 P0 |
| **OB-002** | `DBLINK` 跨库查询报错 `ORA-02019` | OB 租户隔离，不支持传统 DBLink | 方案 1：同租户多 Schema 访问<br>方案 2：OBCDC 同步到同租户<br>方案 3：应用层聚合 | 🔴 P0 |
| **OB-003** | `UTL_FILE` 读写文件失败 | OB 容器化/分布式，无共享文件系统 | **剥离到应用层**：对象存储 + 外部表 / Java 存储过程替代 | 🔴 P0 |
| **OB-004** | `BITMAP INDEX` 创建报错 | OB 不支持位图索引 | 改 `B-tree + 列存` / `向量引擎` (OLAP 场景) | 🟠 P1 |
| **OB-005** | `DECODE/NVL/NVL2` 在 MySQL 模式报错 | MySQL 模式不支持 Oracle 函数 | **坚决用 Oracle 模式** 或全量改写为 `CASE/COALESCE` | 🔴 P0 |
| **OB-006** | `CONNECT BY` 递归查询性能退化 | OB 优化器对深度递归估算不准 | 改写为 `WITH RECURSIVE` / 物化路径 / 应用层递归 | 🟠 P1 |
| **OB-007** | `AUTONOMOUS_TRANSACTION` 死锁 | 自治事务与主事务锁顺序不一致 | 统一锁顺序 / 缩短自治事务 / 改异步消息 | 🟠 P1 |
| **OB-008** | `DBMS_JOB` 作业不执行 | OB 需启用 `OBSCHEDULER` 租户级调度器 | 迁移后执行 `ALTER SYSTEM SET enable_obscheduler = TRUE` | 🔴 P0 |
| **OB-009** | `MV FAST REFRESH ON COMMIT` 失败 | MV Log 未同步创建 / 主键缺失 | 迁移脚本显式建 `MV LOG`、确保主键 | 🟠 P1 |
| **OB-010** | `ROWID` 依赖业务报错 | OB `ROWID` 为逻辑主键编码，非物理地址 | **代码扫描清理**：禁止业务依赖 ROWID | 🔴 P0 |
| **OB-011** | 大事务 (>100MB) CDC 同步延迟飙升 | OBCDC 单事务内存缓冲 / OB 回放慢 | **拆分大事务** / 调大 `cdc_log_cache_size` / 分批提交 | 🟠 P1 |
| **OB-012** | `SYSDATE` 跨时区不一致 | OB 租户时区 vs 服务器时区 | **统一租户时区**：`ALTER DATABASE SET TIME_ZONE = '+08:00'` | 🔴 P0 |
| **OB-013** | `SEQUENCE CACHE` 导致主键不连续/冲突 | 分布式 Sequence Cache 机制 | 核心表 `NOCACHE` / 业务接受不连续 / 用 `UUID` | 🟠 P1 |
| **OB-014** | `PL/SQL` 包体编译报错 `PLS-00201` | 依赖对象顺序 / 同义词缺失 / 权限 | **按依赖拓扑序编译** / 补齐 `GRANT` / 创建 `PUBLIC SYNONYM` | 🔴 P0 |
| **OB-015** | `HINT` 导致执行计划固化反而变慢 | OB 优化器版本迭代快，老 Hint 失效 | **定期清理/验证 Hint** / 使用 `OUTLINE` 管理计划 | 🟠 P1 |
| **OB-016** | 列存表 (`COLUMN STORE`) 点查极慢 | 列存适合扫描/聚合，不适合点查 | **混合存储**：热数据行存 + 冷数据列存 / `ALTER TABLE ... SET ROW STORE` | 🟠 P1 |
| **OB-017** | 分区裁剪失效 (全表扫描) | 分区键隐式转换 / 函数包裹 / 绑定变量窥探 | **SQL 规范**：分区键无函数/无隐式转换 / `OPT_PARAM('_optimizer_filter_pred_pullup', 'FALSE')` | 🔴 P0 |
| **OB-018** | `MERGE INTO` 并发死锁 | OB 锁粒度与 Oracle 差异 | 加 `/*+ ORDERED */` / 调整 `ON` 条件顺序 / 乐观锁重试 | 🟠 P1 |
| **OB-019** | 租户资源隔离失效 (噪声邻居) | Resource Unit 配额未生效 / `MIN_CPU` 未设置 | **强制配额**：`CREATE RESOURCE UNIT ... MIN_CPU=4, MAX_CPU=16` | 🔴 P0 |
| **OB-020** | 备份恢复演练失败 (PITR 点位不准) | 日志归档模式未开 / `LOG_ARCHIVE_DEST` 配置错误 | **上线前必跑** 季度级 PITR 恢复演练，RTO/RPO 量化 | 🔴 P0 |

---

## 7️⃣ 性能调优差异化策略 (Oracle DBA → OB DBA 思维转变)

| 维度 | Oracle 思维 | OceanBase 思维 | 关键动作 |
|------|-------------|----------------|----------|
| **统计信息** | 手动 `DBMS_STATS` 定时收集 | **自动收集 + 增量统计** 为主 | 关闭手动 Job，监控 `DBA_OPTSTAT_OPERATIONS` |
| **执行计划管理** | `SQL Plan Baseline` / `SQL Profile` / `Outline` | **`OUTLINE` (Plan Binding)** / `OPT_PARAM` | 建立核心 SQL Plan Binding 库 |
| **并行执行** | `PARALLEL DEGREE` / `PX SERVER` 池 | **OB PX 引擎** (算子级并行、跨节点交换) | 核心跑批/报表显式 `/*+ PARALLEL(N) */` |
| **分区裁剪** | `PARTITION PRUNING` 依赖静态分区 | **动态分区裁剪 + 分区级统计信息** | 保持分区键干净，收集分区级统计信息 |
| **索引策略** | B-tree / Bitmap / Function-based / Domain | **B-tree / 全局索引 / 局部索引 / 列存倒排 / 向量索引** | OLTP 用行存 B-tree，OLAP 用列存/向量 |
| **内存管理** | SGA/PGA 手动调优 | **MemStore (LSM Tree) + BlockCache + SQL Engine Memory** | 监控 `MemStore` 刷盘、Compaction 延迟 |
| **锁/并发** | 行锁/表锁/库锁 / `V$LOCK` | **MVCC + 行锁 (Paxos 日志锁) / 无表锁升级** | 关注 `GV$OB_LOCKS`、长事务监控 |
| **备份恢复** | RMAN / Data Guard / Flashback | **全量/增量备份 + PITR / 租户级 Flashback / 物理备库** | 配置 `LOG_ARCHIVE`、定期校验备份集 |
| **高可用** | RAC / Data Guard / GoldenGate | **Paxos 多副本 (3/5 副本) / 同城双活 / 两地三中心** | 设置 `REPLICA_NUM=3`、`LOCALITY='F@z1,F@z2,F@z3'` |
| **监控指标** | AWR/ASH/ADDM / `V$` 视图 | **OCP 内置大盘 / `GV$OB_*` 视图 / Prometheus Exporter** | 建立 OB 专用监控体系 |

---

## 8️⃣ 国产化信创适配清单 (麒麟/统信/欧拉 + 鲲鹏/海光/飞腾)

| 层级 | 适配项 | 验收标准 |
|------|--------|----------|
| **OS** | 内核参数 (`vm.swappiness=0`、`transparent_hugepage=never`、`net.core.somaxconn=65535`) | `ob_deploy_check.py` 全项通过 |
| **CPU** | 架构指令集兼容 (ARMv8 / x86_64 / LoongArch) | OB 编译版本匹配 CPU 架构 |
| **存储** | NVMe SSD / 国产存储 (华为/杉岩/云锋) / 多路径 | `fio` 测试满足 OB 延迟/IOPS 基线 |
| **网络** | 万兆/2.5万兆 / RDMA / 国产交换机 (华为/中兴/烽火) | 单流延迟 < 50μs、丢包率 0 |
| **安全** | 商密算法 (SM2/SM3/SM4) / 等保三级 / 信创白名单 | OB 企业版商密模块加载正常、审计日志合规 |
| **虚拟化** | KVM / 国产虚拟化 (SmartX/易捷/华为 FusionSphere) | 裸金属性能基线 ≥ 95% |
| **容器化** | K8s (KubeSphere/ACK/TCK) / 国产容器运行时 (iSula/Kata) | OB Operator 管理集群正常 |
| **监控** | Prometheus + Grafana / 国产监控 (夜莺/闪灵/观测云) | 全指标采集正常、告警触达 |
| **备份** | 国产备份软件 (华为/威睿/博科/威胁猎手) / 对象存储 (OBS/MinIO/CEPH) | 恢复演练 RTO/RPO 达标 |
| **认证** | **信创适配认证证书** (工信部/中国信通院/各省信创工委) | 纳入采购目录、招标资质满足 |

---

## 9️⃣ 迁移交付清单 (签收依据)

| 类别 | 交付物 | 格式 | 验收标准 |
|------|--------|------|----------|
| **评估** | OMA 兼容性报告、改造工时估算、风险登记册 | Excel/PDF | P0 项 0 悬而未决 |
| **Schema** | 目标端 DDL 脚本、适配补丁包、对象对比报告 | SQL/Markdown | 核心对象 100% 迁移、编译通过 |
| **数据** | 全量校验报告 (行数/Checksum/抽样)、增量同步监控大盘 | HTML/Grafana | 核心表 0 差异、延迟 < 5s |
| **应用** | 双写代码、Feature Flag 配置、回滚脚本、压测报告 | Git/PR/PDF | 核心链路 P99 ≤ 基线 × 1.2 |
| **运维** | 部署拓扑、备份策略、巡检清单、应急预案、扩容 SOP | Markdown/Confluence | 可直接上手操作 |
| **性能** | 核心 SQL 执行计划对比、资源利用率基线、容量规划表 | PDF/Excel | 达标或有优化计划 |
| **安全** | 等保测评报告、商密合规证明、数据脱敏方案、审计配置 | PDF | 满足监管要求 |
| **复盘** | 项目时间线、问题复盘、经验沉淀、未解决风险 | PPT/Word | 干系人确认签字 |

---

## 🔟 附录：一键诊断 SQL 包 (Oracle 模式)

```sql
-- 1. 扫描不兼容对象 (迁移前跑源端 Oracle)
SELECT owner, object_type, object_name
FROM dba_objects
WHERE object_type IN ('PACKAGE','PACKAGE BODY','PROCEDURE','FUNCTION','TRIGGER','VIEW','MATERIALIZED VIEW')
  AND status = 'INVALID';

-- 2. 发现 INTERVAL 分区表 (需预创建分区)
SELECT table_name, partitioning_type, subpartitioning_type
FROM dba_part_tables
WHERE partitioning_type = 'RANGE' AND interval = 'YES';

-- 3. 发现 DBLINK 依赖
SELECT owner, name, type, referenced_owner, referenced_name, referenced_type
FROM dba_dependencies
WHERE referenced_type = 'DATABASE LINK';

-- 4. 发现 UTL_FILE/UTL_HTTP/UTL_SMTP 依赖
SELECT owner, name, type, line, text
FROM dba_source
WHERE UPPER(text) LIKE '%UTL_FILE%'
   OR UPPER(text) LIKE '%UTL_HTTP%'
   OR UPPER(text) LIKE '%UTL_SMTP%'
   OR UPPER(text) LIKE '%UTL_MAIL%';

-- 5. 发现 BITMAP INDEX
SELECT owner, index_name, table_name
FROM dba_indexes
WHERE index_type = 'BITMAP';

-- 6. 发现 ROWID 依赖
SELECT owner, name, type, line
FROM dba_source
WHERE UPPER(text) LIKE '%ROWID%'
  AND type IN ('PACKAGE BODY','PROCEDURE','FUNCTION','TRIGGER');

-- 7. 发现 AUTONOMOUS_TRANSACTION
SELECT owner, name, type, line
FROM dba_source
WHERE UPPER(text) LIKE '%PRAGMA AUTONOMOUS_TRANSACTION%';

-- 8. 发现 SEQUENCE CACHE 值 (评估主键连续性)
SELECT sequence_owner, sequence_name, cache_size
FROM dba_sequences
WHERE cache_size > 20;

-- 9. 迁移后 OB 端：检查分区裁剪是否生效
EXPLAIN SELECT * FROM orders WHERE order_date >= '2024-01-01';
-- 观察输出中的 `partitions` 列是否只显示目标分区

-- 10. OB 端：检查序列值与最大 ID 差距
SELECT seq.sequence_owner, seq.sequence_name, seq.last_number,
       (SELECT MAX(id) FROM all_tables t WHERE t.table_name = REPLACE(seq.sequence_name, '_SEQ', '')) AS max_id
FROM dba_sequences seq
WHERE seq.sequence_owner NOT IN ('SYS','SYSTEM');

-- 11. OB 端：检查租户资源配额
SELECT tenant_id, name, unit_config_id, max_cpu, min_cpu, memory_size, log_disk_size
FROM DBA_OB_TENANTS
WHERE tenant_id > 1000;

-- 12. OB 端：检查备份状态
SELECT * FROM DBA_OB_BACKUP_JOBS WHERE status != 'SUCCESS' ORDER BY start_time DESC LIMIT 20;

-- 13. OB 端：检查 Compaction 积压 (影响读性能)
SELECT svr_ip, svr_port, ls_id, tablet_id, compaction_score, last_compaction_time
FROM GV$OB_TABLETS
WHERE compaction_score > 100
ORDER BY compaction_score DESC LIMIT 50;
```

---

## 📌 版本记录

| 版本 | 日期 | 变更 |
|------|------|------|
| v1.0 | 2025-07-24 | 初版：4 大实战案例、完整兼容性差异表、工具链、12 周流程、20 避坑、调优思维转变、信创清单、交付清单、诊断 SQL |

---

> **核心口诀**：
> **Oracle 模式首选、OMA 先评估、Schema 先行、OBDumper 全量、OBCDC 增量、双写幂等、分级校验、灰度分阶段、回滚随时练、INTERVAL 预分区、DBLink 去租户、UTL_FILE 下沉应用、BITMAP 改列存、ROWID 禁业务、自治事务防死锁、序列 NOCACHE、分区键干净、PITR 必演练、信创全栈配。**

---

*文档版本：v1.0 | 维护者：OceanBase 迁移交付专家组 | 保密等级：内部机密 | 适用：Oracle 11g/12c/19c/21c → OceanBase 4.2+/4.3+ (Oracle 模式优先) 迁移项目*