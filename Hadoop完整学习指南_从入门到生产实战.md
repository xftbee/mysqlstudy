# Hadoop 完整学习指南：从入门到生产实战

> **适用人群**：大数据工程师、数据分析师、运维工程师、面试准备者  
> **版本基准**：Hadoop 3.3.x / CDH 6.x / HDP 3.x  
> **最后更新**：2024 年

---

## 📚 目录
1. [核心概念与架构](#1-核心概念与架构)
2. [HDFS 分布式文件系统](#2-hdfs-分布式文件系统)
3. [YARN 资源调度系统](#3-yarn-资源调度系统)
4. [MapReduce 计算框架](#4-mapreduce-计算框架)
5. [生态系统核心组件](#5-生态系统核心组件)
6. [集群部署与配置优化](#6-集群部署与配置优化)
7. [运维监控与故障排查](#7-运维监控与故障排查)
8. [性能调优实战](#8-性能调优实战)
9. [安全与权限管理](#9-安全与权限管理)
10. [云原生与现代化演进](#10-云原生与现代化演进)
11. [面试高频题库](#11-面试高频题库)

---

## 1️⃣ 核心概念与架构

### 1.1 Hadoop 是什么？
> **Apache Hadoop** 是一个开源分布式计算框架，允许使用简单的编程模型跨计算机集群对大规模数据集进行分布式存储和处理。

**核心设计哲学**：
- **移动计算比移动数据更划算** —— 计算向数据靠拢
- **硬件故障是常态** —— 通过软件冗余实现高可用
- **横向扩展** —— 廉价商用服务器组建集群

### 1.2 核心三大组件

```
┌─────────────────────────────────────────────────────────────────┐
│                        Hadoop 栈                                 │
├─────────────────────┬─────────────────────┬─────────────────────┤
│      HDFS           │       YARN          │      MapReduce      │
│  (分布式存储)        │   (资源调度/管理)    │   (分布式计算)       │
├─────────────────────┼─────────────────────┼─────────────────────┤
│ • NameNode          │ • ResourceManager   │ • MapTask           │
│ • DataNode          │ • NodeManager       │ • ReduceTask        │
│ • Secondary NN      │ • ApplicationMaster │ • JobHistoryServer  │
│ • JournalNode (HA)  │ • Container         │ • Shuffle           │
└─────────────────────┴─────────────────────┴─────────────────────┘
```

### 1.3 版本演进关键点

| 版本 | 关键特性 | 生产建议 |
|------|---------|---------|
| **1.x** | 单点 NameNode、MRv1 (JobTracker/TaskTracker) | ❌ 已淘汰 |
| **2.x** | **HA (NN Federation/QJM)**、YARN (MRv2)、Federation | ✅ 成熟稳定 |
| **3.x** | **Erasure Coding (EC)**、Docker 容器化、GPU 调度、S3Guard、动态配置 | ✅ **推荐新建集群** |

---

## 2️⃣ HDFS 分布式文件系统

### 2.1 架构设计

```
┌──────────────────────────────────────────────────────────────────┐
│                           HDFS 架构                                 │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Client ──▶ NameNode (元数据管理)                                 │
│    │           │                                                  │
│    │           ▼                                                  │
│    │      ┌─────────┐     ┌─────────┐     ┌─────────┐           │
│    └────▶│DataNode │◀───▶│DataNode │◀───▶│DataNode │...        │
│          │ (存储)   │     │ (存储)   │     │ (存储)   │           │
│          └─────────┘     └─────────┘     └─────────┘           │
│                                                                  │
│  关键特性：                                                       │
│  • 块大小：128MB (可配，默认 dfs.blocksize=134217728)             │
│  • 副本数：3 (可配，默认 dfs.replication=3)                       │
│  • 写一次，读多次；不支持随机修改 (Append 支持有限)                │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 2.2 核心角色详解

| 角色 | 职责 | 关键配置 | HA 方案 |
|------|------|---------|---------|
| **NameNode (NN)** | 管理文件系统命名空间、元数据 (FsImage/Edits)、Block 映射、租约管理 | `dfs.namenode.name.dir`<br>`dfs.namenode.edits.dir`<br>`dfs.namenode.handler.count=100` | **QJM (Quorum Journal Manager)** + ZKFC 自动故障转移 |
| **DataNode (DN)** | 存储 Block、心跳汇报、块校验、副本复制、缓存管理 | `dfs.datanode.data.dir`<br>`dfs.datanode.max.transfer.threads=4096`<br>`dfs.datanode.fsdataset.volume.choosing.policy` | 无状态，自动注册 |
| **Secondary NN / Standby NN** | 定期合并 FsImage + Edits (Checkpoint)、HA 时为热备 | `dfs.namenode.checkpoint.period=3600`<br>`dfs.namenode.checkpoint.txns=1000000` | 共享 Edits 目录 (QJM/NFS) |

### 2.3 读写流程详解

#### 写流程
```
Client → NN (创建文件元数据、分配 Block ID、返回 DN 列表)
    ↓
Client → DN1 (Pipeline 建立: DN1→DN2→DN3)
    ↓
Client 发送 Packet (64KB) → DN1 → DN2 → DN3 (流水线复制)
    ↓
DN3 ACK → DN2 → DN1 → Client (ACK 反向传播)
    ↓
Client 发送下一个 Packet...
    ↓
最后 Close → NN 确认写入完成、提交租约
```

#### 读流程
```
Client → NN (获取 Block 位置列表，按网络拓扑排序：本节点 > 同机架 > 跨机架)
    ↓
Client 并行/串行读取 DN (读取校验和验证)
    ↓
Checksum 校验失败 → 报告 NN → 从其他副本读取 → 标记坏块
```

### 2.4 高可用 (HA) 架构

```
┌─────────────────────────────────────────────────────────────────┐
│                      HDFS HA (Active/Standby)                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────┐         ┌─────────┐         ┌─────────┐          │
│   │ ZKFC    │         │ ZKFC    │         │ ZKFC    │          │
│   │ (Failover│         │ (Failover│         │ (Failover│          │
│   │ Controller)        │ Controller)        │ Controller)      │
│   └────┬────┘         └────┬────┘         └────┬────┘          │
│        │                  │                  │                 │
│        ▼                  ▼                  ▼                 │
│   ┌─────────┐         ┌─────────┐         ┌─────────┐         │
│   │ NN1     │◀───────▶│ QJM     │◀───────▶│ NN2     │         │
│   │ (Active)│  Edits  │ (3/5节点)│  Edits  │(Standby)│         │
│   └─────────┘  同步   └─────────┘  同步   └─────────┘         │
│        │                                     │                │
│        │     ┌─────────────────────────┐    │                │
│        └────▶│      DataNodes          │◀───┘                │
│              │ (同时向两个 NN 发送心跳)  │                   │
│              └─────────────────────────┘                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**HA 关键配置**：
```xml
<!-- hdfs-site.xml -->
<property>
  <name>dfs.nameservices</name>
  <value>mycluster</value>
</property>
<property>
  <name>dfs.ha.namenodes.mycluster</name>
  <value>nn1,nn2</value>
</property>
<property>
  <name>dfs.namenode.rpc-address.mycluster.nn1</name>
  <value>host1:8020</value>
</property>
<property>
  <name>dfs.namenode.rpc-address.mycluster.nn2</name>
  <value>host2:8020</value>
</property>
<property>
  <name>dfs.namenode.shared.edits.dir</name>
  <value>qjournal://jn1:8485;jn2:8485;jn3:8485/mycluster</value>
</property>
<property>
  <name>dfs.client.failover.proxy.provider.mycluster</name>
  <value>org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider</value>
</property>
```

### 2.5 Erasure Coding (EC) - Hadoop 3.x 新特性

> **原理**：类似 RAID 5/6，将数据分成 k 个数据块 + m 个校验块，任意 k 个块可恢复数据

| 副本策略 | 存储开销 | 容错能力 | 适用场景 |
|---------|---------|---------|---------|
| **3 副本** | 300% | 丢 2 节点 | 热数据、高频访问 |
| **RS-6-3 (EC)** | **150%** | 丢 3 节点 | 温/冷数据、归档、日志 |
| **RS-10-4 (EC)** | **140%** | 丢 4 节点 | 极冷数据、合规归档 |

```bash
# 设置 EC 策略
hdfs ec -setPolicy -path /cold_data -policy RS-6-3-1048576
# 查看策略
hdfs ec -getPolicy -path /cold_data
```

---

## 3️⃣ YARN 资源调度系统

### 3.1 架构设计

```
┌─────────────────────────────────────────────────────────────────┐
│                         YARN 架构                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  ResourceManager (RM)                    │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │   │
│  │  │ Scheduler   │  │Application  │  │  NodeManager│      │   │
│  │  │ (调度器)     │  │Master管理   │  │  监控       │      │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘      │   │
│  └─────────────────────────────────────────────────────────┘   │
│            ▲                    ▲                    ▲          │
│            │ RPC               │ RPC                │ 心跳      │
│  ┌─────────┴─────────┐ ┌───────┴───────┐ ┌────────┴────────┐  │
│  │   NodeManager 1   │ │   NodeManager 2 │ │   NodeManager N │  │
│  │  ┌─────────────┐  │ │  ┌─────────────┐  │ │  ┌─────────────┐│  │
│  │  │ Container 1 │  │ │  │ Container 3 │  │ │  │ Container 5 ││  │
│  │  │ Container 2 │  │ │  │ Container 4 │  │ │  │ Container 6 ││  │
│  │  └─────────────┘  │ │  └─────────────┘  │ │  └─────────────┘│  │
│  └───────────────────┘ └───────────────────┘ └─────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 核心角色

| 组件 | 职责 | 关键点 |
|------|------|-------|
| **ResourceManager (RM)** | 全局资源调度、应用生命周期管理 | **单点** → HA (Active/Standby + ZK) |
| **NodeManager (NM)** | 单节点资源管理 (CPU/内存/磁盘/GPU)、Container 启动监控、日志聚合 | 向 RM 汇报心跳、资源使用 |
| **ApplicationMaster (AM)** | 单应用任务切分、向 RM 申请资源、监控任务进容错 | 每个应用独立进程、可重试 |
| **Container** | 资源隔离单元 (CPU Core + Memory + Disk + GPU) | Linux Cgroups 隔离 |

### 3.3 调度器对比与选择

| 调度器 | 核心策略 | 优点 | 缺点 | 适用场景 |
|--------|---------|------|------|---------|
| **FIFO** | 先进先出 | 简单、无饥饿 | 无优先级、大作业阻塞小作业 | 测试/简单批处理 |
| **Capacity Scheduler** | **多队列、容量保证、弹性分配、标签调度** | **多租户隔离、生产级标配、层级队列** | 配置复杂 | **企业生产环境首选** |
| **Fair Scheduler** | 公平共享、抢占、动态权重 | 自动平衡、支持抢占、配置相对简单 | 抢占可能导致任务重跑 | 多用户交互式查询 (Hive/Presto) |

#### Capacity Scheduler 核心配置模版
```xml
<!-- capacity-scheduler.xml -->
<property>
  <name>yarn.scheduler.capacity.root.queues</name>
  <value>prod,dev,etl</value>  <!-- 顶层队列 -->
</property>

<!-- 生产队列：占 60%，可抢占 dev -->
<property>
  <name>yarn.scheduler.capacity.root.prod.capacity</name>
  <value>60</value>
</property>
<property>
  <name>yarn.scheduler.capacity.root.prod.maximum-capacity</name>
  <value>90</value>  <!-- 峰值可借用至 90% -->
</property>
<property>
  <name>yarn.scheduler.capacity.root.prod.user-limit-factor</name>
  <value>2</value>  <!-- 单用户最多占队列 2 倍资源 -->
</property>
<property>
  <name>yarn.scheduler.capacity.root.prod.priority</name>
  <value>10</value>  <!-- 优先级高，可抢占低优先级队列 -->
</property>

<!-- 开发队列：占 20%，可被抢占 -->
<property>
  <name>yarn.scheduler.capacity.root.dev.capacity</name>
  <value>20</value>
</property>
<property>
  <name>yarn.scheduler.capacity.root.dev.maximum-capacity</name>
  <value>40</value>
</property>

<!-- 标签调度：GPU 专用队列 -->
<property>
  <name>yarn.scheduler.capacity.root.etl.accessible-node-labels</name>
  <value>GPU</value>
</property>
<property>
  <name>yarn.scheduler.capacity.root.etl.accessible-node-labels.GPU.capacity</name>
  <value>100</value>
</property>
```

### 3.4 资源模型与 Container 申请流程

```
Client 提交应用
    ↓
RM 启动 AppMaster (Container 0)
    ↓
AM 向 RM 注册、请求资源 (ResourceRequest: priority, resource, node/rack locality)
    ↓
RM Scheduler 分配 Container (根据队列容量、标签、局部性)
    ↓
AM 与 NM 通信启动 Container (启动脚本、环境变量、资源限制)
    ↓
Container 运行 Task (Map/Reduce/Spark Executor/Flink TaskManager)
    ↓
Task 完成 → AM 释放 Container → AM 申请下一批
    ↓
所有任务完成 → AM 向 RM 申请注销 → RM 回收资源
```

### 3.5 关键调优参数

```yaml
# yarn-site.xml 核心调优
yarn.nodemanager.resource.memory-mb: 80% 物理内存 (留 20% 给 OS)
yarn.nodemanager.resource.cpu-vcores: 物理核数 - 1~2
yarn.scheduler.minimum-allocation-mb: 1024 (最小 1GB)
yarn.scheduler.maximum-allocation-mb: 节点总内存
yarn.scheduler.minimum-allocation-vcores: 1
yarn.scheduler.maximum-allocation-vcores: 节点总核数

# Container 启动优化
yarn.nodemanager.container-executor.class: org.apache.hadoop.yarn.server.nodemanager.LinuxContainerExecutor
yarn.nodemanager.linux-container-executor.cgroups.mount: true
yarn.nodemanager.linux-container-executor.cgroups.mount-path: /sys/fs/cgroup

# 日志聚合 (必开)
yarn.log-aggregation-enable: true
yarn.log-aggregation.retain-seconds: 604800 (7天)
yarn.nodemanager.remote-app-log-dir: /tmp/logs
yarn.nodemanager.remote-app-log-dir-suffix: logs

# 预emption 抢占 (Fair/Capacity 都支持)
yarn.resourcemanager.scheduler.monitor.enable: true
yarn.resourcemanager.monitor.capacity.preemption.total_preemption_per_round: 0.1
```

---

## 4️⃣ MapReduce 计算框架

### 4.1 核心编程模型

```
Input Splits → Map Tasks → Shuffle (Partition/Sort/Spill/Merge) → Reduce Tasks → Output

详细流程：
┌─────────────────────────────────────────────────────────────────────────────┐
│ MAP 端                                                                      │
│  InputFormat.getSplits() → RecordReader.read() → map(k,v) →                │
│  写入环形内存缓冲区 (默认 100MB, io.sort.mb) →                               │
│  达到阈值 (80%) → Spill 到磁盘 (Sort + Partition + Combiner 可选) →         │
│  多个 Spill 文件 → Merge (归并排序) → 单个大文件 (分区有序)                  │
├─────────────────────────────────────────────────────────────────────────────┤
│ SHUFFLE 端 (Reduce Task 启动 Fetcher 线程)                                  │
│  HTTP 拉取 Map 输出 → 内存/磁盾缓冲 → Merge (Sort) → 归并排序输出给 Reduce  │
├─────────────────────────────────────────────────────────────────────────────┤
│ REDUCE 端                                                                   │
│  reduce(k, Iterable<v>) → 输出 → OutputFormat.write()                       │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Shuffle 深度解析 (性能瓶颈核心)

| 阶段 | 关键参数 | 调优建议 |
|------|---------|---------|
| **Map 输出** | `mapreduce.task.io.sort.mb` (默认 100MB)<br>`mapreduce.task.io.sort.factor` (默认 10)<br>`mapreduce.map.output.compress` (true)<br>`mapreduce.map.output.compress.codec` (Snappy/Zstd) | 增大 sort.mb 减少 Spill 次数；开启压缩减少网络/磁盘 IO |
| **Partition** | `mapreduce.job.partitioner.class` (默认 HashPartitioner) | 数据倾斜时自定义 Partitioner 或采样分区 (TotalOrderPartitioner) |
| **Reduce 拉取** | `mapreduce.reduce.shuffle.parallelcopies` (默认 5)<br>`mapreduce.reduce.shuffle.input.buffer.percent` (默认 0.7) | 增加并行拷贝数；调整内存缓冲比例避免 OOM |
| **Reduce 归并** | `mapreduce.reduce.merge.inmem.threshold` (默认 1000)<br>`mapreduce.task.io.sort.factor` | 调整归并因子减少磁盘读写轮数 |

### 4.3 常见 MapReduce 优化模式

```java
// 1. Combiner 本地聚合 (仅适用于满足结合律/交换律的操作: SUM/MAX/MIN/COUNT)
job.setCombinerClass(IntSumReducer.class);

// 2. 自定义 Partitioner 解决数据倾斜
public class SkewedPartitioner extends Partitioner<Text, IntWritable> {
    private static final Set<String> HOT_KEYS = Set.of("null", "", "unknown", "bot");
    @Override
    public int getPartition(Text key, IntWritable value, int numReduceTasks) {
        if (HOT_KEYS.contains(key.toString())) {
            return numReduceTasks - 1; // 热键单独分区
        }
        return (key.hashCode() & Integer.MAX_VALUE) % (numReduceTasks - 1);
    }
}

// 3. Map 端 Join (小表加载到内存/分布式缓存)
@Override
protected void setup(Context context) {
    URI[] cacheFiles = context.getCacheFiles();
    // 读取小表到 HashMap
    loadSmallTable(cacheFiles[0]);
}
@Override
protected void map(LongWritable key, Text value, Context context) {
    // 本地 Join，无 Shuffle
    joinWithCachedTable(value);
}

// 4. 输出压缩
job.setOutputFormatClass(SequenceFileOutputFormat.class);
SequenceFileOutputFormat.setOutputCompressionType(job, CompressionType.BLOCK);
SequenceFileOutputFormat.setCompressOutput(job, true);
```

### 4.4 MapReduce vs 现代计算引擎对比

| 维度 | MapReduce | Spark | Flink | Tez |
|------|-----------|-------|-------|-----|
| **计算模型** | 磁盘迭代 (Map→Shuffle→Reduce) | 内存 DAG (RDD/DataFrame) | 流批一体 (Operator Chain) | DAG + 数据流 |
| **迭代计算** | 极慢 (每轮写磁盘) | **快** (内存缓存) | 快 (增量迭代) | 快 (顶点复用) |
| **容错** | Task 级重试 | Lineage 血统重算 | Checkpoint + Savepoint | 顶点级重试 |
| **延迟** | 分钟级 | 秒级 (Sub-second) | **毫秒级 (Event-time)** | 秒级 |
| **SQL 支持** | Hive on MR | Spark SQL | Flink SQL | Hive on Tez |
| **生产现状** | **遗留维护** | **主流批处理** | **主流流处理** | Hive/Presto 底层 |

> **结论**：新项目**不建议直接写 MR**，使用 Spark/Flink/SQL 引擎；但理解 MR 原理对调优 Shuffle、排序、分区至关重要。

---

## 5️⃣ 生态系统核心组件

### 5.1 数据仓库与查询引擎

| 组件 | 定位 | 核心特性 | 选型建议 |
|------|------|---------|---------|
| **Hive** | SQL on Hadoop (批处理) | 元数据管理、分区/桶表、ACID (3.x)、向量化执行 | **离线数仓标配**、大宽表聚合、ETL |
| **Spark SQL** | 统一批流 SQL 引擎 | Catalyst 优化器、代码生成、Delta Lake 集成 | 复杂 ETL、机器学习特征工程、交互式分析 |
| **Presto/Trino** | 联邦查询引擎 | 多源联查 (MySQL/PG/ES/Hive/Kafka)、无存储、极速下推 | **跨库联查**、Ad-hoc 分析、数据湖查询 |
| **Doris/StarRocks** | 实时 OLAP | 列存、向量化、物化视图、Join 优化、高并发点查 | **实时大屏、报表、用户行为分析** |
| **ClickHouse** | 列式 OLAP | MergeTree、极致压缩、物化视图、SIMD 优化 | 宽表聚合、日志分析、时序数据 |
| **Druid** | 实时分析数据库 | 列存、倒排索引、实时摄入、近实时聚合 | 事件流分析、监控指标、用户画像 |

### 5.2 消息队列与流处理

| 组件 | 定位 | 核心特性 | 选型建议 |
|------|------|---------|---------|
| **Kafka** | 分布式日志/消息队列 | 高吞吐、持久化、Exactly-once、流生态核心 | **数据总线标配**、日志收集、事件溯源 |
| **Flink** | 有状态流处理 | Event-time、Watermark、Checkpoint、状态后端 | **实时计算首选**、风控、推荐、监控告警 |
| **Spark Streaming** | 微批流处理 | DStructured Streaming、与批统一 API | 简单 ETL、已有 Spark 栈团队 |
| **Pulsar** | 云原生消息队列 | 分层存储、多租户、Geo-replication、Functions | 云原生架构、多租户、Serverless |

### 5.3 NoSQL 与宽表存储

| 组件 | 数据模型 | 核心特性 | 典型场景 |
|------|---------|---------|---------|
| **HBase** | 宽表 (LSM-Tree) | 强一致、海量稀疏、协处理器、RegionServer | 用户画像、订单明细、时序数据、画像标签 |
| **Cassandra** | 宽表 (LSM) | AP 最终一致、多 DC、无单点、轻量级事务 | 跨地域、高可用写入、物联网 |
| **MongoDB** | 文档 (B-Tree) | 富查询、聚合管道、Sharding、ACID 事务 | 内容管理、目录、日志、快速迭代 |
| **Redis** | KV/数据结构 | 内存极速、持久化、Cluster、Lua 脚本 | 缓存、会话、排行榜、限流、实时计数 |

### 5.4 调度与编排

| 组件 | 定位 | 核心特性 |
|------|------|---------|
| **Airflow** | 工作流调度 | DAG、Python 定义、丰富 Operator、UI 可视化、重跑/回补 |
| **DolphinScheduler** | 国产分布式调度 | DAG、可视化拖拽、多租户、告警、任务依赖、国产化友好 |
| **Azkaban** | 老牌作业调度 | Job 依赖、Web UI、嵌入式 Jetty、轻量 |

### 5.5 元数据与治理

| 组件 | 功能 |
|------|------|
| **Atlas** | 血缘追踪、分类标记、数据发现、合规审计 |
| **Amundsen** | 数据发现、表/字段文档、所有者、热度排序 |
| **DataHub** | 实时元数据、血缘、影响分析、数据契约 |

---

## 6️⃣ 集群部署与配置优化

### 6.1 硬件规划建议 (参考配置)

| 角色 | CPU | 内存 | 磁盘 | 网络 | 部署建议 |
|------|-----|------|------|------|---------|
| **NameNode (HA x2)** | 32C+ | 128GB+ | SSD 500GB (元数据) + HDD (Edits) | 10Gbps+ | **物理隔离**、不混布 DN |
| **JournalNode (x3/5)** | 8C | 32GB | SSD 200GB | 10Gbps | 独立部署、跨机架 |
| **ZooKeeper (x3/5)** | 8C | 16GB | SSD 100GB | 1Gbps | 独立集群、不共用 |
| **ResourceManager (HA x2)** | 16C | 64GB | SSD 200GB | 10Gbps | 独立或与 NN 共机 |
| **DataNode / NodeManager** | 64C+ | 256GB+ | **12~24 块 HDD (4-8TB/块) + 1-2 块 NVMe (缓存/临时)** | 25Gbps+ | **核心存算节点**、JBOD 模式 |
| **Edge/Gateway/Client** | 16C | 64GB | SSD 500GB | 10Gbps | 客户端提交、HiveServer2、Hue、Jupyter |

> **关键原则**：
> - **计算存储比**：建议 1:4 ~ 1:8 (内存:原始磁盘 TB)
> - **磁盘直挂 (JBOD)**，不要 RAID，HDFS 自己做副本/EC
> - **网络非阻塞**：Leaf-Spine 架构、ECMP、PFC/ECN 开启

### 6.2 操作系统内核优化 (Linux)

```bash
# /etc/sysctl.conf
# 内存管理
vm.swappiness = 1                    # 极力避免 Swap
vm.dirty_ratio = 10                  # 脏页刷盘阈值
vm.dirty_background_ratio = 5
vm.overcommit_memory = 1             # 允许过度提交 (JVM 需要)
vm.max_map_count = 262144            # ES/HBase 需要

# 网络优化
net.core.somaxconn = 65535
net.core.netdev_max_backlog = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_keepalive_time = 300
net.ipv4.tcp_max_tw_buckets = 65535

# 文件系统
fs.file-max = 6553500
fs.nr_open = 6553500

# 透明大页 (THP) - 必须关闭
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
# 写入 /etc/rc.local 或 systemd service 永久生效

# 磁盘调度器 (HDD: deadline/mq-deadline; SSD/NVMe: none/kyber)
echo mq-deadline > /sys/block/sdX/queue/scheduler
echo 256 > /sys/block/sdX/queue/nr_requests
```

```bash
# /etc/security/limits.conf
* soft nofile 655350
* hard nofile 655350
* soft nproc 655350
* hard nproc 655350
* soft memlock unlimited
* hard memlock unlimited

# /etc/fstab - 数据盘挂载选项
/dev/sdb1  /data1  xfs  defaults,noatime,nodiratime,inode64,allocsize=128m  0  0
```

### 6.3 JVM 统一调优模版

```bash
# hadoop-env.sh / yarn-env.sh / mapred-env.sh
# 基础模版 (根据角色调整 -Xmx)
export HADOOP_HEAPSIZE=4096  # 单位 MB，NN/RM 建议 16G-32G，DN/NM 4-8G

# 统一 GC 日志
export HADOOP_GC_OPTS="-XX:+UseG1GC \
  -XX:MaxGCPauseMillis=200 \
  -XX:InitiatingHeapOccupancyPercent=45 \
  -XX:+ParallelRefProcEnabled \
  -XX:+PrintGCDetails -XX:+PrintGCDateStamps \
  -Xloggc:/var/log/hadoop/gc-%p-%t.log \
  -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 -XX:GCLogFileSize=100M"

# Direct Memory (Netty/Shuffle 大量用到)
export HADOOP_DIRECT_MEMORY=2048

# JMX 监控
export HADOOP_JMX_OPTS="-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.port=9999"
```

### 6.4 核心配置清单 (生产必改)

#### HDFS (hdfs-site.xml)
```xml
<!-- 基础 -->
<property><name>dfs.blocksize</name><value>134217728</value></property>  <!-- 128MB -->
<property><name>dfs.replication</name><value>3</value></property>
<property><name>dfs.namenode.handler.count</name><value>200</value></property>
<property><name>dfs.datanode.max.transfer.threads</name><value>8192</value></property>

<!-- 性能 -->
<property><name>dfs.datanode.fsdataset.volume.choosing.policy</name><value>org.apache.hadoop.hdfs.server.datanode.fsdataset.AvailableSpaceVolumeChoosingPolicy</value></property>
<property><name>dfs.datanode.read.chunk.size</name><value>262144</value></property>  <!-- 256KB -->

<!-- 短路读 (同机读优化) -->
<property><name>dfs.client.read.shortcircuit</name><value>true</value></property>
<property><name>dfs.domain.socket.path</name><value>/var/run/hadoop/dn.socket</value></property>

<!-- 缓存指令 -->
<property><name>dfs.datanode.max.locked.memory</name><value>10737418240</value></property>  <!-- 10GB -->

<!-- EC 策略 -->
<property><name>dfs.namenode.ec.policies.enabled</name><value>RS-6-3-1048576,RS-3-2-1048576</value></property>

<!-- 安全 -->
<property><name>dfs.encrypt.data.transfer</name><value>true</value></property>
<property><name>dfs.encrypt.data.transfer.algorithm</name><value>AES/CTR/NoPadding</value></property>
```

#### YARN (yarn-site.xml)
```xml
<!-- 资源 -->
<property><name>yarn.nodemanager.resource.memory-mb</name><value>204800</value></property>  <!-- 200GB -->
<property><name>yarn.nodemanager.resource.cpu-vcores</name><value>60</value></property>
<property><name>yarn.scheduler.minimum-allocation-mb</name><value>1024</value></property>
<property><name>yarn.scheduler.maximum-allocation-mb</name><value>204800</value></property>
<property><name>yarn.scheduler.minimum-allocation-vcores</name><value>1</value></property>
<property><name>yarn.scheduler.maximum-allocation-vcores</name><value>60</value></property>

<!-- 调度器 -->
<property><name>yarn.resourcemanager.scheduler.class</name><value>org.apache.hadoop.yarn.server.resourcemanager.scheduler.capacity.CapacityScheduler</value></property>

<!-- 抢占 -->
<property><name>yarn.resourcemanager.scheduler.monitor.enable</name><value>true</value></property>
<property><name>yarn.resourcemanager.monitor.capacity.preemption.monitoring_interval</name><value>30000</value></property>

<!-- Container 启动优化 -->
<property><name>yarn.nodemanager.container-executor.class</name><value>org.apache.hadoop.yarn.server.nodemanager.LinuxContainerExecutor</value></property>
<property><name>yarn.nodemanager.linux-container-executor.cgroups.mount</name><value>true</value></property>
<property><name>yarn.nodemanager.linux-container-executor.cgroups.mount-path</name><value>/sys/fs/cgroup</value></property>
<property><name>yarn.nodemanager.linux-container-executor.cgroups.hierarchy</name><value>yarn</value></property>

<!-- 日志聚合 -->
<property><name>yarn.log-aggregation-enable</name><value>true</value></property>
<property><name>yarn.log-aggregation.retain-seconds</name><value>604800</value></property>
<property><name>yarn.nodemanager.remote-app-log-dir</name><value>/tmp/logs</value></property>
<property><name>yarn.nodemanager.remote-app-log-dir-suffix</name><value>logs</value></property>

<!-- 时间线服务 (历史查询) -->
<property><name>yarn.timeline-service.enabled</name><value>true</value></property>
<property><name>yarn.timeline-service.generic-application-history.enabled</name><value>true</value></property>
<property><name>yarn.timeline-service.generic-application-history.store-class</name><value>org.apache.hadoop.yarn.server.timeline.GenericApplicationHistoryStore</value></property>
```

#### MapReduce (mapred-site.xml)
```xml
<property><name>mapreduce.framework.name</name><value>yarn</value></property>

<!-- Map 端 -->
<property><name>mapreduce.map.memory.mb</name><value>4096</value></property>
<property><name>mapreduce.map.java.opts</name><value>-Xmx3276m -XX:+UseG1GC</value></property>
<property><name>mapreduce.task.io.sort.mb</name><value>512</value></property>
<property><name>mapreduce.map.output.compress</name><value>true</value></property>
<property><name>mapreduce.map.output.compress.codec</name><value>org.apache.hadoop.io.compress.SnappyCodec</value></property>

<!-- Reduce 端 -->
<property><name>mapreduce.reduce.memory.mb</name><value>8192</value></property>
<property><name>mapreduce.reduce.java.opts</name><value>-Xmx6553m -XX:+UseG1GC</value></property>
<property><name>mapreduce.reduce.shuffle.parallelcopies</name><value>20</value></property>
<property><name>mapreduce.reduce.shuffle.input.buffer.percent</name><value>0.8</value></property>
<property><name>mapreduce.task.io.sort.factor</name><value>100</value></property>

<!-- 推测执行 (防慢任务) -->
<property><name>mapreduce.map.speculative</name><value>true</value></property>
<property><name>mapreduce.reduce.speculative</name><value>true</value></property>
```

---

## 7️⃣ 运维监控与故障排查

### 7.1 核心监控指标体系

| 层级 | 关键指标 | 告警阈值建议 | 采集方式 |
|------|---------|-------------|---------|
| **HDFS - NN** | `PendingReplicationBlocks`、 `UnderReplicatedBlocks`、 `MissingBlocks`、 `CorruptBlocks`、 `BlockPoolUsed`、 `FSNamesystemState`、 `RpcQueueTime_avg_time`、 `EditLogRollTime_avg_time` | Pending>1000 持续 10min<br>Missing>0 立即<br>Corrupt>0 立即<br>RpcQueueTime>500ms | JMX Exporter + Prometheus |
| **HDFS - DN** | `RemainingSpace`、 `DfsUsed`、 `BlockPoolUsed`、 `BlocksVerified`、 `BlocksCorrupted`、 `HeartbeatInterval_avg_time`、 `NetworkErrors` | 剩余<15%<br>心跳丢失>3次<br>磁盘错误>0 | JMX + Node Exporter |
| **YARN - RM** | `AppsSubmitted`、`AppsRunning`、`AppsPending`、`AppsCompleted`、`AppsFailed`、`AllocatedMB`/`AllocatedVCores`、`AvailableMB`/`AvailableVCores`、`QueueMetrics` (pending/running/allocated) | Pending>100 持续 5min<br>资源利用率>90% 持续<br>队列公平性偏差>30% | JMX + RM REST API |
| **YARN - NM** | `ContainersLaunched`、`ContainersFailed`、`NodeManagerHealth`、`PhysicalMemoryUsed`/`VirtualMemoryUsed`、`DiskUsage` | 磁盘>90%<br>Container 失败率>5%<br>NM 不健康 | JMX + Node Exporter |
| **OS** | CPU 负载、内存可用、磁盘 IOPS/利用率/延迟、网络吞吐/丢包、TCP 连接数、inode 使用率 | Load>核数*2<br>Mem Available<10%<br>Disk util>85%<br>iowait>20% | Node Exporter |

### 7.2 常用运维命令速查

```bash
# ========== HDFS 运维 ==========
# 集群健康检查
hdfs dfsadmin -report -live -dead -decommissioning
hdfs fsck / -files -blocks -racks -openforwrite

# 安全模式
hdfs dfsadmin -safemode get
hdfs dfsadmin -safemode leave

# 副本修复
hdfs fsck / -replicate -delete  # 删除损坏块/过度复制
hdfs balancer -threshold 10     # 磁盘均衡 (10% 阈值)
hdfs mover -p /cold_data        # EC 数据迁移

# 快照管理
hdfs dfsadmin -allowSnapshot /user/hive/warehouse
hdfs dfs -createSnapshot /user/hive/warehouse/table_snapshot_$(date +%Y%m%d)
hdfs dfs -deleteSnapshot /user/hive/warehouse table_snapshot_20240101

# 元数据恢复 (紧急)
# 1. 从 Standby NN 拷贝 FsImage
# 2. 导入: hdfs namenode -importCheckpoint
# 3. 或: hdfs namenode -recover

# ========== YARN 运维 ==========
# 应用管理
yarn application -list -appStates RUNNING,ACCEPTED
yarn application -kill <app_id>
yarn application -status <app_id>

# 节点管理
yarn node -list -all
yarn node -list -states RUNNING,UNHEALTHY,LOST,DECOMMISSIONED
yarn rmadmin -decommissionNode <host:port>  # 优雅下线
yarn rmadmin -refreshNodes

# 队列查看
yarn queue -status root.prod
yarn queue -status root.dev

# Container 日志
yarn logs -applicationId <app_id> -containerId <container_id> -size 10000

# ========== 常用排查 ==========
# 查看大文件/目录
hdfs dfs -du -h -s /user/* | sort -hr | head -20

# 查找小文件
hdfs fsck / -files | grep "repl=" | awk '{print $1, $2}' | sort -k2 -n

# NameNode 内存分析 (jmap/jhat/arthas)
jmap -histo:live <pid> | head -30
# 或使用 arthas: dashboard / jvm / heapdump / ognl '@java.lang.Runtime@getRuntime().freeMemory()'

# 网络连通性
nc -zv <nn_host> 8020 9000
telnet <rm_host> 8032
```

### 7.3 典型故障场景与处理 SOP

| 故障现象 | 可能原因 | 排查步骤 | 处理方案 |
|---------|---------|---------|---------|
| **NN 内存飙升/Full GC 频繁** | 小文件过多、元数据膨胀、Lease 积压 | 1. `jmap -histo` 看对象分布<br>2. `dfs.namenode.fs-limits.min-block-size` 检查<br>3. `hdfs fsck` 统计文件数 | 合并小文件、归档冷数据、调大 NN Heap、开启 Quota 限制 |
| **DN 磁盘故障/标记 Bad** | 物理磁盘损坏、控制器故障、文件系统错误 | 1. `smartctl -a /dev/sdX`<br>2. `dmesg -T \| grep -i error`<br>3. `hdfs fsck` 看坏块分布 | 1. 更换磁盘<br>2. `hdfs diskbalancer` 重平衡<br>3. 严重时 DN 重启/重装 |
| **RM HA 切换频繁/脑裂** | 网络抖动、ZK 会话超时、GC 停顿 | 1. 检查 ZK 日志 `Session expired`<br>2. NN/RM GC 日志看停顿<br>3. 网络 `ping/traceroute` 丢包 | 调大 `zookeeper.session.timeout` (默认 20s→60s)、优化 GC、网络冗余 |
| **YARN 任务长时间 Pending** | 队列资源不足、标签不匹配、AM 启动失败 | 1. `yarn queue -status` 看队列用量<br>2. `yarn application -status` 看诊断信息<br>3. NM 日志看 Container 启动报错 | 扩容/调整队列配额、修复 Node Label、检查镜像/环境变量 |
| **Shuffle 读写失败/慢** | 磁盘 IO 瓶颈、网络拥塞、内存不足 Spill 过多 | 1. `iostat -xmt 1` 看磁盘利用率/await<br>2. `sar -n DEV 1` 看网络<br>3. Task 日志看 Spill/Merge 次数 | 增加磁盘/换 SSD、调大 `mapreduce.task.io.sort.mb`、开启压缩、调整 Reduce 并行度 |
| **Hive/Spark 任务数据倾斜** | Key 分布极不均 (Null/默认值/热点) | 1. 采样分析 `SELECT key, COUNT(*) FROM table GROUP BY key ORDER BY 2 DESC LIMIT 10`<br>2. 看 Spark UI Storage/Shuffle Read 偏差 | 打散热键 (加随机前缀)、Map 端聚合、倾斜 Join 优化 (Broadcast/Skew Join Hint) |

---

## 8️⃣ 性能调优实战

### 8.1 调优方法论

```
┌─────────────────────────────────────────────────────────────────┐
│                    性能调优闭环                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 确定目标 (SLA)  ──▶  2. 建立基线 (Benchmark)                │
│       │                          │                               │
│       ▼                          ▼                               │
│  7. 验证固化 ◀─── 6. 变更实施 ◀─── 5. 根因分析 ◀─── 4. 瓶颈定位  │
│       ▲                          │              │               │
│       │                          ▼              ▼               │
│       └───────────────── 3. 压测复现 ◀─── 资源/代码/配置/数据     │
│                                                                 │
│  核心原则：                                                      │
│  • 一次只改一个变量，对照基线对比                                │
│  • 优先解决「木桶短板」(CPU/内存/磁盘/网络/锁/GC)                │
│  • 关注 P99/P999 延迟，而非平均值                                │
│  • 从数据倾斜、Shuffle、GC、IO、网络五大维度入手                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 8.2 典型调优场景实战

#### 场景 1：海量小文件治理
```bash
# 1. 现状评估
hdfs fsck / -files | grep "Total files"  # 文件总数
hdfs fsck / -files | awk '{print $1}' | sort | uniq -c | sort -nr | head  # 目录分布

# 2. 解决方案组合拳
# A. 业务侧：合并写入 (Kafka/Flume 按时间/大小滚动、SequenceFile/ORC/Parquet)
# B. 计算侧：MapReduce/Spark 合并 (CombineFileInputFormat / coalesce / repartition)
# C. 存储侧：Hive 表分区/分桶、Archive 归档 (hadoop archive)、EC 冷存储
# D. 元数据侧：NameNode Federation (联邦) 拆分命名空间、Quota 限制

# 3. Hive 合并小文件实战
SET hive.merge.mapfiles=true;
SET hive.merge.mapredfiles=true;
SET hive.merge.size.per.task=256000000;  -- 256MB
SET hive.merge.smallfiles.avgsize=16000000; -- 16MB
INSERT OVERWRITE TABLE target PARTITION(dt) SELECT * FROM source;

# 4. Archive 归档 (仅适合极少访问)
hadoop archive -archiveName logs_2023.har -p /logs/2023 /archive
# 访问: hdfs dfs -ls har:///archive/logs_2023.har/
```

#### 场景 2：Shuffle 调优 (MR/Spark 通用)
```bash
# 症状：Task 耗时长、Shuffle Read/Write 大、Spill 次数多、GC 频繁

# 核心参数 (MR)
mapreduce.task.io.sort.mb=512           # 环形缓冲 512MB (默认 100)
mapreduce.task.io.sort.factor=100       # 归并因子 100 (默认 10)
mapreduce.map.output.compress=true      # Map 输出压缩
mapreduce.map.output.compress.codec=org.apache.hadoop.io.compress.SnappyCodec
mapreduce.reduce.shuffle.parallelcopies=20  # 并行拷贝
mapreduce.reduce.shuffle.input.buffer.percent=0.8  # 内存缓冲 80%
mapreduce.reduce.merge.inmem.threshold=0  # 直接磁盘归并 (避免内存压力)

# Spark 对应参数
spark.shuffle.file.buffer=512k
spark.reducer.maxSizeInFlight=96m
spark.shuffle.sort.bypassMergeThreshold=500
spark.shuffle.compress=true
spark.shuffle.spill.compress=true
spark.io.compression.codec=snappy
```

#### 场景 3：数据倾斜终极解法
```sql
-- Hive/Spark SQL 方案
-- 1. 打散热键 (随机前缀)
SELECT /*+ MAPJOIN(small) */ 
  CASE WHEN key IN ('hot1','hot2') THEN CONCAT(key, '_', CAST(RAND()*100 AS INT)) ELSE key END AS new_key,
  value
FROM big_table
JOIN small_table ON ...

-- 2. 两阶段聚合 (先局部聚合再全局)
SELECT key, SUM(cnt) FROM (
  SELECT key, COUNT(*) AS cnt FROM big_table GROUP BY key
) t GROUP BY key;

-- 3. Skew Join Hint (Spark 3.0+ / Hive 3.0+)
SELECT /*+ SKEW_JOIN(hot_key) */ * FROM big_table JOIN small_table ON big_table.key = small_table.key;

-- 4. 单独处理热键 (分拆 Union)
WITH hot AS (SELECT * FROM big_table WHERE key IN ('hot1','hot2')),
     normal AS (SELECT * FROM big_table WHERE key NOT IN ('hot1','hot2'))
SELECT * FROM hot JOIN small_table ...
UNION ALL
SELECT * FROM normal JOIN small_table ...
```

#### 场景 4：NameNode 优化
```xml
<!-- 1. 编辑日志优化 -->
<property>
  <name>dfs.namenode.edits.dir</name>
  <value>/mnt/ssd/nn/edits</value>  <!-- SSD 专用盘 -->
</property>

<!-- 2. RPC 线程池 -->
<property>
  <name>dfs.namenode.handler.count</name>
  <value>200</value>  <!-- 核数 * 4~8 -->
</property>
<property>
  <name>ipc.server.read.threadpool.size</name>
  <value>128</value>
</property>

<!-- 3. 租约管理 -->
<property>
  <name>dfs.lease.soft.limit</name>
  <value>60</value>
</property>
<property>
  <name>dfs.lease.hard.limit</name>
  <value>300</value>
</property>

<!-- 4. 缓存指令 (热数据 Pin 内存) -->
hdfs cacheadmin -addDirective -path /hot_table -pool hdfs -force -replication 1 -ttl never
```

---

## 9️⃣ 安全与权限管理

### 9.1 Kerberos 认证体系

```
┌─────────────────────────────────────────────────────────────────┐
│                    Kerberos 认证流程                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Client                                                         │
│    │                                                            │
│    │ 1. AS-REQ (用户名)                                         │
│    ▼                                                            │
│  ┌─────────┐                                                    │
│  │   KDC   │  (Authentication Server)                           │
│  │   AS    │                                                    │
│  └────┬────┘                                                    │
│       │ 2. AS-REP (TGT + Session Key)                          │
│       ▼                                                         │
│    Client 本地缓存 TGT                                           │
│       │                                                            │
│       │ 3. TGS-REQ (TGT + 服务 SPN)                              │
│       ▼                                                            │
│  ┌─────────┐                                                    │
│  │   KDC   │  (Ticket Granting Server)                          │
│  │   TGS   │                                                    │
│  └────┬────┘                                                    │
│       │ 4. TGS-REP (Service Ticket + Service Session Key)       │
│       ▼                                                         │
│    Client                                                       │
│       │                                                            │
│       │ 5. AP-REQ (Service Ticket + Authenticator)              │
│       ▼                                                         │
│  ┌─────────────┐                                                │
│  │  HDFS/YARN  │  (Service)                                     │
│  │  Service    │                                                │
│  └─────────────┘                                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 部署要点
```bash
# 1. KDC 服务端 (MIT Kerberos)
# /etc/krb5kdc/kdc.conf
[realms]
  HADOOP.COM = {
    max_renewable_life = 7d
    default_principal_flags = +renewable
  }

# 2. 创建 Principals & Keytabs
# NN: hdfs/nn1.hadoop.com@HADOOP.COM
# DN: hdfs/dn1.hadoop.com@HADOOP.COM
# RM: yarn/rm1.hadoop.com@HADOOP.COM
# HTTP: HTTP/nn1.hadoop.com@HADOOP.COM (WebUI SPNEGO)

# 3. 客户端配置 (/etc/krb5.conf)
[libdefaults]
  default_realm = HADOOP.COM
  dns_lookup_kdc = true
  ticket_lifetime = 24h
  renew_lifetime = 7d
  forwardable = true

# 4. Hadoop 核心配置 (core-site.xml)
<property>
  <name>hadoop.security.authentication</name>
  <value>kerberos</value>
</property>
<property>
  <name>hadoop.security.authorization</name>
  <value>true</value>
</property>
<property>
  <name>hadoop.security.auth_to_local</name>
  <value>RULE:[1:$1@$0](.*@HADOOP.COM)s/@.*//</value>
</property>

# 5. 启动前 kinit
kinit -kt /etc/security/keytabs/hdfs.headless.keytab hdfs/nn1.hadoop.com@HADOOP.COM
# 定时刷新 (crontab)
0 */6 * * * kinit -kt /etc/security/keytabs/hdfs.headless.keytab hdfs/nn1.hadoop.com@HADOOP.COM
```

### 9.2 权限模型 (ACL + Ranger)

```bash
# HDFS 基础权限 (POSIX + ACL)
hixr = 读/写/执行)
hdfs dfs -chmod 750 /user/hive/warehouse
hdfs dfs -chown hive:hive /user/hive/warehouse

# ACL 精细控制
hdfs dfs -setfacl -m user:analyst:r-x /user/hive/warehouse/db.table
hdfs dfs -setfacl -m group:bi:r-x /user/hive/warehouse/db.table
hdfs dfs -setfacl -m default:user:etl:rwx /user/hive/warehouse/db.table  # 继承

# Ranger 策略 (Web UI 配置，核心概念)
# Resource: database=db, table=table, column=col
# Access: SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER
# User/Group: analyst, bi_group
# Conditions: IP范围、时间窗口、标签匹配 (PII/敏感数据)
# Masking/Row-filter: 敏感列掩码、行级过滤
```

### 9.3 加密体系

| 层级 | 方案 | 适用场景 |
|------|------|---------|
| **传输加密** | TLS 1.2+ (NN/DN/RM/NM/Client 双向认证) | 全链路、合规要求 |
| **静态加密 (TDE)** | HDFS Transparent Encryption (KeyProvider + KMS) | 敏感表列、PII 数据、合规落盘 |
| **应用层加密** | 列级加密 (Hive/Spark UDF + KMS) | 字段级隔离、多租户密钥隔离 |

```xml
<!-- HDFS 加密区配置 -->
<property>
  <name>dfs.encrypt.data.transfer</name>
  <value>true</value>
</property>
<property>
  <name>dfs.encryption.key.provider.uri</name>
  <value>kms://http@kms1:9292,kms://http@kms2:9292</value>
</property>

# 创建加密区
hdfs crypto -createZone -keyName mykey -path /secure/pii
# 查看
hdfs crypto -listZones
```

---

## 🔟 云原生与现代化演进

### 10.1 容器化部署架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    Hadoop on Kubernetes                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Kubernetes Cluster                          │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐    │   │
│  │  │ NN Pod   │ │ NN Pod   │ │ RM Pod   │ │ RM Pod   │    │   │
│  │  │ (Stateful│ │ (Stateful│ │ (Deploy) │ │ (Deploy) │    │   │
│  │  │  Set)    │ │  Set)    │ │          │ │          │    │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘    │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐    │   │
│  │  │ DN Pod   │ │ DN Pod   │ │ NM Pod   │ │ NM Pod   │    │   │
│  │  │(DaemonSet)           │ │(DaemonSet)            │    │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘    │   │
│  │                                                          │   │
│  │  Storage: CSI (LocalPV / Ceph / EBS / JuiceFS)           │   │
│  │  Network: HostNetwork / CNI (Calico/Cilium)              │   │
│  │  Config: ConfigMap + Secret (Keytab)                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  核心项目：Apache Hadoop Operator / Apache YARN on K8s          │
│  生产建议：有状态组件 (NN/DN) 谨慎容器化，RM/NM/Client 优先    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 10.2 存算分离架构 (云厂商标配)

```
┌─────────────────────────────────────────────────────────────────┐
│                   存算分离演进路线                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  传统 Hadoop:  计算+存储耦合在同一组机器                          │
│       │                                                         │
│       ▼                                                         │
│  计算存储比固定 → 资源浪费 (CPU 满了磁盘空，或磁盘满了 CPU 闲)   │
│       │                                                         │
│       ▼                                                         │
│  Hadoop 3 + EC + 缓存 → 部分解耦                                 │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  云原生存算分离:                                           │   │
│  │  • 存储层: S3/OSS/GCS/JuiceFS/MinIO (无限弹性、多副本/EC)  │   │
│  │  • 计算层: K8s Pod / EMR Serverless / Spark on K8s        │   │
│  │  • 元数据: Hive Metastore / Iceberg / Hudi / Delta Lake   │   │
│  │  • 缓存加速: Alluxio / Fluid / 本地 NVMe Cache             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  优势: 秒级弹性、按需付费、多引擎共享存储、版本隔离、灾备简单   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 10.3 数据湖格式对比 (Iceberg/Hudi/Delta)

| 特性 | **Apache Iceberg** | **Apache Hudi** | **Delta Lake** |
|------|-------------------|----------------|----------------|
| **核心理念** | 表格式标准、快照隔离、Schema 演进 | 流式摄入、增量处理、记录级更新 | ACID 事务、时间旅行、统一批流 |
| **写入模式** | Copy-on-Write / Merge-on-Read | COW / MOR | Merge-on-Read (默认) |
| **更新/删除** | ✅ 位置删除文件 / 平等删除 | ✅ Merge-on-Read 实时合并 | ✅ Merge 支持 |
| **时间旅行** | ✅ 快照 ID / 时间戳 | ✅ 即时时间旅行 | ✅ 版本号/时间戳 |
| **分区演进** | ✅ 隐式分区、分区字段变更无需重写 | ⚠️ 有限支持 | ❌ 不支持 |
| **并发控制** | 乐观锁 (Snapshot Isolation) | 乐观锁 (OCC) / 非阻塞 | 乐观锁 |
| **流式读** | ✅ Flink/Spark Structured Streaming | ✅ 原生增量查询 | ✅ CDF (Change Data Feed) |
| **生态绑定** | 引擎无关 (Flink/Spark/Trino/Presto) | Spark/Flink 强绑定 | Databricks/Spark 生态最强 |
| **推荐场景** | **通用数据湖标准、多引擎、复杂 Schema 演进** | **CDC 实时入湖、低延迟更新、upsert 密集** | **Databricks 栈、纯 Spark 生态、ML 特征存储** |

---

## 11️⃣ 面试高频题库 (含参考答案)

### 11.1 HDFS 篇

| 题目 | 核心考点 | 參考答案要点 |
|------|---------|-------------|
| **HDFS 读写流程详述** | Pipeline、ACK、Checksum、网络拓扑感知 | 写: Client→NN→DN Pipeline→ACK 反向；读: Client→NN→最近副本→Checksum 校验 |
| **NameNode HA 如何实现？** | QJM、ZKFC、共享 Edits、租约机制 | Active/Standby 共享 JournalNode (Paxos)；ZKFC 监控健康、自动切换；Standby 同步 Edits 做 Checkpoint |
| **小文件问题危害与解决** | NN 内存、RPC 压力、MapTask 数、磁盘寻道 | 危害: NN OOM、启动慢、任务碎片化；解: 业务合并、MR/Spark 合并、Archive、Har、Federation、Quota |
| **Erasure Coding 原理与权衡** | RS 编码、存储开销、CPU 开销、恢复带宽、读性能 | k+m 编码，存储 1+m/k；适合冷数据；写/读/恢复需额外计算/网络；不适合热数据 |
| **DataNode 心跳与块汇报机制** | 心跳间隔、块报告周期、增量/全量、死节点判定 | 心跳 3s；块报告 6h (全量) + 定时增量；10min 无心跳标记 Dead；块恢复由 NN 发起 |
| **短路读原理** | Unix Domain Socket、绕过网络栈、本地读 | Client 与 DN 同节点时，通过域套接字直接读 Block 文件，零拷贝，降低延迟 |

### 11.2 YARN 篇

| 题目 | 核心考点 | 參考答案要点 |
|------|---------|-------------|
| **Capacity Scheduler 与 Fair Scheduler 区别** | 队列模型、抢占、资源保证、配置复杂度 | CS: 层级队列、容量保证、标签调度、抢占可控、生产首选；Fair: 动态公平、抢占激进、配置简单、适合交互查询 |
| **Container 启动全流程** | AM 请求 → RM 分配 → NM 启动 → 资源隔离 | AM 发 ResourceRequest → RM Scheduler 分配 Container Token → AM 向 NM 发 StartContainerRequest → NM 向 RM 校验 Token → NM 创建 Cgroup/用户目录 → 启动进程 |
| **YARN 如何实现资源隔离？** | Cgroups、CPU/内存限制、Disk/Network 隔离 | LinuxContainerExecutor + Cgroups (memory/cpu/cpuset/blkio)；Container 级资源限制；标签调度物理隔离 |
| **AM 故障如何恢复？** | 重试机制、状态持久化、容器复用 | RM 重启 AM (重试 `yarn.resourcemanager.am.max-retries`)；AM 持久化状态到 HDFS/StateStore；Container 复用避免重算 |
| **如何解决队列资源饥饿？** | 抢占、弹性容量、标签、优先级 | 开启 Preemption；配置 `maximum-capacity` 借用空闲；Node Label 绑定专用资源；Priority 优先级调度 |

### 11.3 MapReduce / Shuffle 篇

| 题目 | 核心考点 | 參考答案要点 |
|------|---------|-------------|
| **Shuffle 过程详解** | Map Spill → Partition/Sort/Combiner → Reduce Fetch → Merge → Reduce | 环形缓冲 → 阈值 Spill → 归并排序 → Reduce 并行拉取 → 内存/磁盘归并 → 送入 Reduce |
| **Combiner 何时生效？限制？** | 可交换/结合律、Reduce 逻辑一致、不改变语义 | 仅作用 Map 端本地聚合；不保证一定运行；不适用平均值/去重/TopN 等非单调聚合 |
| **数据倾斜原因与解决** | Key 分布不均、Null/默认值、热点业务 | 采样分析 → 打散热键/加盐/前缀 → Map 端预聚合 → 自定义 Partitioner → 两阶段聚合 → Skew Join Hint → 热键拆分 Union |
| **MR 与 Spark Shuffle 区别** | Pull vs Push、文件 vs 内存、Sort vs Hash | MR: Reduce Pull、磁盘文件、全排序；Spark: Map Push、内存/磁盘混合、Hash Partition、Sort-Based Shuffle (Tungsten) |

### 11.4 生态与架构篇

| 题目 | 核心考点 | 參考答案要点 |
|------|---------|-------------|
| **Hive on MR vs Tez vs Spark 性能差异** | 执行引擎、DAG、容错、内存、启动开销 | MR: 磁盘迭代、启动慢；Tez: DAG 顶点复用、容器复用、边缘传输；Spark: 内存 DAG、代码生成、全阶段流水线 |
| **Kafka 与 HDFS 数据一致性如何保证？** | Exactly-once、幂等、事务、Checkpoint | Kafka 生产者幂等+事务；Flink/Sink 端 Checkpoint + 两阶段提交；HDFS 租约+原子重命名 |
| **Iceberg/Hudi/Delta 核心区别** | 写入模式、更新机制、分区演进、生态 | 见第 10.3 章对比表 |
| **数据湖 vs 数仓 vs 湖仓一体** | 存储/计算/元数据/治理/场景 | 数仓: 结构化、Schema-on-write、高性能 OLAP；数据湖: 原始、Schema-on-read、低成本存储；湖仓一体: 开放表格式+ACID+统一元数据+多引擎 |

### 11.5 运维与调优篇

| 题目 | 核心考点 | 參考答案要点 |
|------|---------|-------------|
| **NN 内存飙升如何排查？** | jmap/arthas、小文件、租约、配额 | jmap -histo 看 INode/INodeDirectory 数量；fsck 统计文件数；检查 lease 恢复线程；配额限制目录文件数 |
| **YARN 任务长时间 Pending 原因** | 队列配额、标签、AM 启动失败、资源碎片 | yarn queue 看 used/capacity；检查 Node Label 匹配；AM 日志看 Container 启动报错；RM UI 看碎片化 |
| **磁盘热点/数据倾斜如何发现？** | iostat、hdfs fsck、DN WebUI、Block 分布 | iostat -xmt 1 看 %util/await；fsck -files 看块分布；DN 页面看各磁盘使用率；Balancer/Diskbalancer 均衡 |
| **生产集群升级/滚动重启方案** | 滚动、状态检查、回滚预案、客户端兼容 | 1. 备库验证 2. 配置灰度 3. 滚动重启 DN/NM (先 DN 后 NM) 4. 重启 NN/RM (HA 切主) 5. 客户端升级 6. 验证作业 |

---

## 📖 附录：推荐学习路径与资源

### 学习路线图 (建议 3-6 个月)

```
Phase 1: 基础夯实 (2-3 周)
├── Linux 系统/网络/存储/Shell/Python
├── Java 核心 (集合/并发/JVM/GC/Netty)
├── Hadoop 核心原理 (HDFS/YARN/MapReduce) - 读源码关键类
└── 搭建伪分布式/全分布式集群 (VM/VirtualBox/云服务器)

Phase 2: 生态精通 (4-6 周)
├── Hive/HBase/Spark/Flink/Kafka - 选 2-3 个深入
├── 调优实战: 参数配置、SQL 优化、Shuffle 调优、GC 调优
├── 运维工具: Ambari/Cloudera Manager / 自动化部署
└── 监控告警: Prometheus+Grafana / OpenFalcon / Nightingale

Phase 3: 进阶专精 (持续)
├── 源码阅读: NN HA/QJM、RM Scheduler、Shuffle Manager
├── 内核调优: CPU 绑核、内存大页、网络调优、文件系统
├── 云原生: K8s Operator、存算分离、数据湖治理
└── 输出: 博客/开源贡献/技术分享/面试复盘
```

### 必读源码模块 (按优先级)

| 组件 | 核心包/类 | 学习目标 |
|------|----------|---------|
| **HDFS** | `DFSClient`、`NameNode`、`FSNamesystem`、`BlockManager`、`DataNode`、`BlockPoolSliceStorage` | 读写流程、租约、块管理、心跳、HA 切换 |
| **YARN** | `ResourceManager`、`CapacityScheduler`/`FairScheduler`、`NodeManager`、`ContainerLauncher`、`AMLauncher` | 调度算法、容器生命周期、资源模型、抢占 |
| **MapReduce** | `MapTask`/`ReduceTask`、`ShuffleHandler`/`ShuffleClient`、`Merger`/`SpillThread` | Shuffle 全链路、排序归并、内存管理 |
| **Common** | `RPC` (PB)、`IPC`、`Security` (Token/DelegationToken)、`Metrics2`、`Configuration` | 通信框架、认证授权、监控埋点、配置加载 |

### 权威资料来源

| 类型 | 资源 |
|------|------|
| **官方文档** | https://hadoop.apache.org/docs/stable/ |
| **源码镜像** | https://github.com/apache/hadoop |
| **设计文档** | HDFS Federation/HA/EC 设计文档 (HADOOP-xxxx JIRA) |
| **书籍** | 《Hadoop 技术内幕》(褚超)、《Hadoop 权威指南》(Tom White) |
| **博客/社区** | Cloudera Engineering Blog、Hortonworks Community、Apache Hadoop Mailing Lists |
| **中文社区** | 大数据 DT、InfoQ 中文、极客时间专栏、知乎大数据话题 |

---

## ✅ 结语

> **Hadoop 不是终点，是起点。**
> 
> 掌握 Hadoop 核心原理 (HDFS/YARN/MR)，你就拥有了理解 **所有大数据系统** 的底层逻辑：无论是 Spark 的 Shuffle、Flink 的 Checkpoint、HBase 的 RegionSplit、还是云厂商的 Serverless 数仓，本质都在 **「存储、计算、调度、容错、一致性」** 这五大维度上做权衡。
> 
> **建议**：
> 1. **手搓集群**至少 3 次 (裸金属/VM/K8s/云托管)
> 2. **读源码** 从「提交一个 WordCount」开始追踪
> 3. **造故障** (杀进程/断网/磁盘满/内存溢出) 练排查
> 4. **写总结** 每个知识点产出一篇可复用的排查/调优清单
> 
> **愿你的集群永远 Healthy，作业永远 Successful！** 🚀

---

*文档版本：v1.0 | 维护者：大数据工程师 | 更新周期：季度 | 反馈：欢迎 PR/Issue*