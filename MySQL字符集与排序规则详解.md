# MySQL 字符集与排序规则全解析

> **适用版本**：MySQL 5.7 / 8.0 / 8.4+  
> **核心结论**：**生产环境统一使用 `utf8mb4` + `utf8mb4_0900_ai_ci` (8.0) 或 `utf8mb4_general_ci` (5.7)**，彻底告别 `utf8` 与 `latin1` 坑。

---

## 1️⃣ 核心概念速记

| 概念 | 定义 | 关系 |
|------|------|------|
| **字符集** | 字符到二进制编码的映射表（如：`'A' → 0x41`、`'中' → 0xE4B8AD`） | **1 个字符集可对应多个排序规则** |
| **排序规则** | 字符比较、排序、分组的规则集（大小写敏感、重音敏感、多语言排序） | **每个字符集有 1 个默认排序规则** |

```
字符集  = "怎么存"  (编码/解码)
排序规则 = "怎么比"  (比较/排序/分组)
```

---

## 2️⃣ MySQL 字符集演进史

| 版本 | 默认字符集 | 关键变化 | 生产建议 |
|------|-----------|----------|----------|
| **≤ 5.6** | `latin1` (单字节) | 历史包袱，不支持中文 | ❌ 禁用 |
| **5.7** | `latin1` → 可改 `utf8mb4` | 引入 `utf8mb4` (真 UTF-8)，`utf8` = `utf8mb3` (仅 BMP) | ✅ 必须显式指定 `utf8mb4` |
| **8.0** | **`utf8mb4`** | 默认排序规则升级为 **Unicode 9.0** (`_0900_ai_ci`)，支持表情符、生僻字、多语言排序 | ✅ 开箱即用，推荐 `_0900_ai_ci` |
| **8.4+** | `utf8mb4` | 进一步优化 Unicode 15.1 支持 | ✅ 同 8.0 |

> **关键区别**：`utf8` (别名 `utf8mb3`) **只存 3 字节字符 (BMP)**，无法存 😀🎉💯 等 4 字节 Emoji/生僻字；`utf8mb4` 完整支持 UTF-8 (1-4 字节)。

---

## 3️⃣ 常用字符集对比表

| 字符集 | 别名 | 最大字节 | 适用场景 | 缺点 |
|--------|------|----------|----------|------|
| **utf8mb4** | utf8 (8.0+) | 4 | **全场景首选** (中英日韩 Emoji 生僻字) | 存储略大、索引长度限制稍严 |
| **utf8mb3** | utf8 (≤5.7) | 3 | 遗留系统兼容 | **不支持 4 字节字符** |
| **latin1** | - | 1 | 纯 ASCII/西欧语言、二进制存储 | 无法存中文，乱码源头 |
| **gbk** | - | 2 | 老旧中文系统 | 非标准、不支持 Emoji、排序规则少 |
| **ascii** | - | 1 | 纯英文/数字/符号 | 极度受限 |
| **binary** | - | 1 | 二进制字节比较 (无字符语义) | 无法做语言感知排序 |

---

## 4️⃣ 排序规则命名规范 (官方标准)

```
utf8mb4_  0900_  ai_  ci
  │        │     │    │
  │        │     │    └─ ci = case insensitive (大小写不敏感)
  │        │     │         cs = case sensitive (大小写敏感)
  │        │     │
  │        │     └─ ai = accent insensitive (重音不敏感)
  │        │           as = accent sensitive (重音敏感)
  │        │
  │        └─ Unicode 版本: 0900 = Unicode 9.0 (8.0 默认)
  │                           0600 = Unicode 6.0 (旧版)
  │                           无前缀 = 旧版算法 (如 general/unicode)
  │
  └─ 字符集前缀
```

### 4.1 主流排序规则对比

| 排序规则 | Unicode 版本 | 大小写 | 重音 | 适用场景 | 性能 |
|----------|-------------|--------|------|----------|------|
| **utf8mb4_0900_ai_ci** | 9.0 | ✅ 不敏感 | ✅ 不敏感 | **8.0 生产首选** (多语言、表情符、自然排序) | 中等 |
| **utf8mb4_0900_as_cs** | 9.0 | ❌ 敏感 | ❌ 敏感 | 精确匹配、密码校验、区分大小写/重音 | 中等 |
| **utf8mb4_general_ci** | 旧算法 | ✅ 不敏感 | ✅ 不敏感 | **5.7 生产首选**，简单、快、兼容性好 | **最快** |
| **utf8mb4_unicode_ci** | 旧算法 | ✅ 不敏感 | ✅ 不敏感 | 旧版多语言排序，比 general 更准但较慢 | 较慢 |
| **utf8mb4_bin** | - | ❌ 敏感 | ❌ 敏感 | 二进制比较、Case-sensitive、最快精确匹配 | **最快** |
| **utf8mb4_zh_0900_as_cs** | 9.0 | ❌ 敏感 | ❌ 敏感 | 中文拼音/笔画排序 (需 8.0+) | 中等 |

> **避坑指南**：
> - ❌ 别用 `utf8mb4_unicode_ci` (旧算法、慢、不支持 Emoji 排序)
> - ❌ 别混用 `_ci` 和 `_cs` 导致隐式转换
> - ✅ 8.0 统一 `_0900_ai_ci`；5.7 统一 `_general_ci`

---

## 5️⃣ 四大作用层级 (优先级由高到低)

```
连接层 (Session)       → SET NAMES / character_set_connection
  ↑
列级 (Column)          → CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci
  ↑
表级 (Table)           → DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
  ↑
库级 (Database)        → CREATE DATABASE ... CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci
  ↑
实例级 (Server)        → my.cnf: character-set-server=utf8mb4
```

### 5.1 实战：全链路统一配置模板

```sql
-- 1. 实例级 (my.cnf / my.ini)
[mysqld]
character-set-server = utf8mb4
collation-server = utf8mb4_0900_ai_ci
init_connect = 'SET NAMES utf8mb4 COLLATE utf8mb4_0900_ai_ci'
skip-character-set-client-handshake  # 强制忽略客户端请求的字符集

[client]
default-character-set = utf8mb4

[mysql]
default-character-set = utf8mb4

-- 2. 库级
CREATE DATABASE mydb
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;

-- 3. 表级 (建表时显式指定，防止库级变更不生效)
CREATE TABLE users (
  id BIGINT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  bio TEXT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_0900_ai_ci;

-- 4. 列级 (特殊需求才覆盖，如密码列用 _bin)
ALTER TABLE users
  MODIFY COLUMN password_hash CHAR(60)
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_bin;  -- 密码必须区分大小写

-- 5. 连接级 (应用层连接池必须设置)
-- Java (HikariCP): connectionInitSql=SET NAMES utf8mb4 COLLATE utf8mb4_0900_ai_ci
-- Python (PyMySQL): charset='utf8mb4', collation='utf8mb4_0900_ai_ci'
-- Go (go-sql-driver): dsn="...&charset=utf8mb4&collation=utf8mb4_0900_ai_ci"
```

---

## 6️⃣ 索引长度限制与字符集的数学关系

### 6.1 InnoDB 索引长度上限

| MySQL 版本 | innodb_large_prefix | 单列索引上限 | 联合索引上限 |
|------------|-------------------|-------------|-------------|
| **5.6** | OFF (默认) | **767 字节** | 3072 字节 |
| **5.7** | ON (默认) | **3072 字节** | 3072 字节 |
| **8.0** | 强制 ON | **3072 字节** | 3072 字节 |

### 6.2 utf8mb4 下 VARCHAR 最大长度计算

```
最大字符数 = 索引字节上限 / 字符集最大字节数
           = 3072 / 4 = 768 字符 (联合索引单列也受此限制)
           = 767 / 4 = 191 字符 (5.6 / large_prefix=OFF)
```

> **实战建议**：
> - `VARCHAR(255)` 在 utf8mb4 + 5.7/8.0 单列索引**安全**
> - `VARCHAR(500)` 单列索引**会报错** (超 768)
> - 联合索引 `(a,b,c)` 总长度 ≤ 768 字符
> - 超长字段建索引用**前缀索引**：`INDEX idx_name (name(50))`

---

## 7️⃣ 常见乱码场景与根因分析

| 现象 | 根因 | 解决 |
|------|------|------|
| **`???` / `锟斤拷`** | 存入时字符集 ≠ 读取时字符集 (如 latin1 存 utf8) | 全链路统一 utf8mb4，检查连接参数 |
| **Emoji 变 `?` / 报错 `Incorrect string value`** | 字符集为 `utf8`/`utf8mb3`/latin1 | `ALTER TABLE ... CONVERT TO CHARACTER SET utf8mb4` |
| **排序错乱 (大小写/重音/多语言混排)** | 排序规则不匹配业务预期 (如 `_ci` 导致 'a'='A') | 选对 `_ci`/`_cs`、`_ai`/`_as`，8.0 用 `_0900_` |
| **JOIN/WHERE 隐式转换导致全表扫描** | 两列字符集/排序规则不同 (如 utf8mb4 vs utf8) | 统一字符集+排序规则，或显式 `CAST(... AS CHAR CHARSET utf8mb4) COLLATE utf8mb4_0900_ai_ci` |
| **mysqldump 导出乱码** | 未指定 `--default-character-set=utf8mb4` | `mysqldump --default-character-set=utf8mb4 ...` |

---

## 8️⃣ 字符集变更实战操作手册

### 8.1 修改库/表/列默认字符集 (仅影响**新数据**)

```sql
-- 库级
ALTER DATABASE mydb CHARACTER SET = utf8mb4 COLLATE = utf8mb4_0900_ai_ci;

-- 表级 (仅新列生效)
ALTER TABLE users DEFAULT CHARACTER SET = utf8mb4 COLLATE = utf8mb4_0900_ai_ci;

-- 列级 (仅新数据生效)
ALTER TABLE users MODIFY COLUMN name VARCHAR(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
```

### 8.2 全量转换现有数据 (慎重！锁表、耗时、需备份)

```sql
-- 单表转换 (推荐 pt-online-schema-change / gh-ost 无锁变更)
ALTER TABLE users CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

-- 全库批量生成转换 SQL (仅供审核，勿直接执行)
SELECT CONCAT('ALTER TABLE `', TABLE_SCHEMA, '`.`', TABLE_NAME, '` CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;')
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'mydb' AND TABLE_COLLATION != 'utf8mb4_0900_ai_ci';
```

> **大表无锁变更方案**：
> 1. **gh-ost** (GitHub) / **pt-online-schema-change** (Percona) — 推荐
> 2. 原理：创建影子表 → 拷贝数据 → 追踪 Binlog 同步增量 → 切换表名
> 3. 变更期间**不锁表、可回滚、可监控进度**

---

## 9️⃣ 连接层字符集变量详解 (排查乱码核心)

```sql
SHOW VARIABLES LIKE 'character_set_%';
SHOW VARIABLES LIKE 'collation_%';
```

| 变量 | 含义 | 典型正确值 | 异常影响 |
|------|------|-----------|----------|
| `character_set_server` | 实例默认字符集 | `utf8mb4` | 新库/表继承此值 |
| `character_set_database` | 当前库字符集 | `utf8mb4` | `USE db` 时生效 |
| `character_set_client` | **客户端发送语句的编码** | `utf8mb4` | **错 → 存入乱码** |
| `character_set_connection` | **Server 解析语句时用的编码** | `utf8mb4` | **错 → 解析乱码** |
| `character_set_results` | **Server 返回结果集的编码** | `utf8mb4` | **错 → 读出乱码** |
| `collation_connection` | **连接层排序规则** | `utf8mb4_0900_ai_ci` | 影响 WHERE/ORDER BY/GROUP BY 比较行为 |

> **一句话口诀**：`SET NAMES utf8mb4 COLLATE utf8mb4_0900_ai_ci` 等价于同时设置 `client`/`connection`/`results` 三个变量。

---

## 🔟 版本差异速查表 (5.7 vs 8.0)

| 特性 | MySQL 5.7 | MySQL 8.0+ |
|------|-----------|------------|
| **默认字符集** | latin1 | **utf8mb4** |
| **默认排序规则** | latin1_swedish_ci | **utf8mb4_0900_ai_ci** |
| **utf8 别名** | utf8mb3 | utf8mb4 (真 UTF-8) |
| **Unicode 版本** | 6.0 (旧算法) | **9.0 / 15.1** (新算法) |
| **排序规则后缀** | `_general_ci` / `_unicode_ci` | **`_0900_ai_ci`** (推荐) |
| **大小写敏感排序** | `_bin` / `_cs` | `_0900_as_cs` / `_bin` |
| **中文排序支持** | 无 | `utf8mb4_zh_0900_as_cs` (拼音/笔画) |
| **表情符排序** | 不支持 (按码点) | **支持** (按 Unicode 语义) |
| **隐式转换警告** | 无 | **有** (性能 Schema 记录) |
| **大表变更** | pt-osc / gh-ost | 同 + **Instant DDL** (部分操作) |

---

## 1️⃣1️⃣ 最佳实践清单 (Checklist)

### ✅ 架构设计期
- [ ] **实例级** `character-set-server=utf8mb4`, `collation-server=utf8mb4_0900_ai_ci` (8.0) / `utf8mb4_general_ci` (5.7)
- [ ] **应用连接池** 强制 `SET NAMES utf8mb4 COLLATE utf8mb4_0900_ai_ci`
- [ ] **所有库/表/列** 显式指定 `CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci`
- [ ] **密码/Token/Hash 列** 单独用 `COLLATE utf8mb4_bin` (区分大小写)
- [ ] **索引长度** 评估：单列 ≤ 768 字符，联合 ≤ 768 字符总和

### ✅ 开发规范期
- [ ] 禁止使用 `utf8`/`utf8mb3`/`latin1`/`gbk` 创建新表
- [ ] 禁止在 SQL 中混用不同字符集列做 JOIN/WHERE/UNION
- [ ] 显式 `CAST(... AS CHAR CHARSET utf8mb4) COLLATE utf8mb4_0900_ai_ci` 处理异构数据源
- [ ] 存储 Emoji/生僻字字段：`VARCHAR(500) CHARSET utf8mb4` + 前端输入校验
- [ ] 使用参数化查询 (PreparedStatement)，避免字符集注入

### ✅ 运维巡检期
- [ ] **每周扫描** `information_schema.COLUMNS` 发现非 utf8mb4 列
- [ ] **监控** `character_set_client`/`connection`/`results` 运行时是否被会话篡改
- [ ] **慢查询分析** 关注 `Charset conversion` / `Collation mismatch` 导致的全表扫描
- [ ] **备份验证** `mysqldump --default-character-set=utf8mb4` 导入演练

---

## 1️⃣2️⃣ 进阶：自定义排序规则 (极少用，了解即可)

```sql
-- 8.0+ 支持 LDML (Locale Data Markup Language) 定制排序
-- 例：自定义德语电话本排序 (ß 等同 ss)
CREATE COLLATION utf8mb4_de_phonebook
  FROM utf8mb4_0900_ai_ci
  LOCALE 'de@collation=phonebook';

-- 查看支持的 Locale
SELECT * FROM INFORMATION_SCHEMA.CHARACTER_SETS WHERE CHARACTER_SET_NAME='utf8mb4';
```

> **生产建议**：除非有极强多语言排序定制需求 (如德语电话本、瑞典语字母表)，**永远用标准 `_0900_ai_ci`**，避免维护成本与兼容性陷阱。

---

## 1️⃣3️⃣ 一张图总结：字符集决策树

```
START
  │
  ├─ 新建实例/库/表？ → YES → 强制 utf8mb4 + _0900_ai_ci (8.0) / _general_ci (5.7)
  │
  ├─ 存 Emoji/生僻字？ → YES → 必须 utf8mb4 (utf8/utf8mb3/latin1/gbk 全挂)
  │
  ├─ 需区分大小写/重音？ (密码、Token、精确匹配)
  │     └─ YES → 该列单独 COLLATE utf8mb4_bin / _0900_as_cs
  │
  ├─ 多语言混排 (中英日韩混合)？
  │     └─ YES → 8.0 用 _0900_ai_ci (Unicode 9.0 多语言排序最优)
  │
  ├─ 旧系统迁移 (latin1/gbk/utf8)？
  │     └─ 1. 备份 2. pt-osc/gh-ost 无锁 CONVERT TO utf8mb4 3. 验证数据完整性
  │
  ├─ 连接乱码？
  │     └─ 检查 client/connection/results 三变量 + 应用连接参数 + SET NAMES
  │
  └─ 索引报错 "Specified key was too long"？
        └─ VARCHAR 长度 ≤ 768 (utf8mb4) / 使用前缀索引 / 升级 5.7+ 开启 large_prefix
```

---

## 📎 附录：常用诊断 SQL

```sql
-- 1. 扫描全库非 utf8mb4 表
SELECT TABLE_SCHEMA, TABLE_NAME, TABLE_COLLATION
FROM information_schema.TABLES
WHERE TABLE_SCHEMA NOT IN ('mysql','sys','performance_schema','information_schema')
  AND TABLE_COLLATION NOT LIKE 'utf8mb4%';

-- 2. 扫描非 utf8mb4 列
SELECT TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME, CHARACTER_SET_NAME, COLLATION_NAME
FROM information_schema.COLUMNS
WHERE CHARACTER_SET_NAME NOT IN ('utf8mb4','binary')
  AND TABLE_SCHEMA NOT IN ('mysql','sys','performance_schema','information_schema');

-- 3. 查看当前连接字符集变量
SHOW SESSION VARIABLES LIKE 'character_set_%';
SHOW SESSION VARIABLES LIKE 'collation_%';

-- 4. 查看表实际字符集 (含分区)
SELECT TABLE_NAME, CCSA.character_set_name, CCSA.collation_name
FROM information_schema.TABLES T
JOIN information_schema.COLLATION_CHARACTER_SET_APPLICABILITY CCSA
  ON T.TABLE_COLLATION = CCSA.collation_name
WHERE T.TABLE_SCHEMA = 'mydb';

-- 5. 检测隐式字符转换导致的全表扫描 (需开启 performance_schema)
SELECT DIGEST_TEXT, COUNT_STAR, SUM_ROWS_EXAMINED
FROM performance_schema.events_statements_summary_by_digest
WHERE DIGEST_TEXT LIKE '%CONVERT%' OR DIGEST_TEXT LIKE '%COLLATE%'
ORDER BY SUM_ROWS_EXAMINED DESC LIMIT 20;
```

---

## 📌 版本记录

| 版本 | 日期 | 变更 |
|------|------|------|
| v1.0 | 2025-07-23 | 初版：覆盖概念、演进、配置、变更、乱码排查、最佳实践、诊断 SQL |

---

> **一句话总结**：  
> **全链路 `utf8mb4` + 统一 `_0900_ai_ci` (8.0) / `_general_ci` (5.7) + 连接层 `SET NAMES` + 密码列 `_bin` + 索引长度 ≤ 768 字符 = 零乱码、零隐式转换、零排序坑。**