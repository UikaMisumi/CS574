# CS574 讲义笔记（续）：数据摄取设计 & 数据转换

> 讲师：Meenakshi Syamkumar | SP2026  
> 来源：Data Ingestion PDF + 录像 SRT（Data Ingestion Part 2 & Data Transformation）

---

## 第三部分：批处理摄取设计（Batch Ingestion Considerations）

### 1. 批处理摄取概述

批处理摄取 = 批量处理数据，从源系统中按照某种边界提取数据子集。

两种批处理模式：

**按时间间隔（Time-Interval）**：传统商业 ETL 数据仓库的经典模式。典型做法是每天在非高峰时段（如夜间）处理一次数据，生成日报。时间间隔固定、均匀切分。

**按数据大小（Size-Based）**：当数据从流系统转移到对象存储时使用。数据被切分为离散块（discrete blocks）以便在 Data Lake 中后续处理。切分标准示例：按事件总字节数。间隔不均匀，取决于数据到达速率。

### 2. Full Snapshots vs Differential Extraction

| | Full Snapshots（全量快照） | Differential Extraction（增量提取） |
|---|---|---|
| 定义 | 每次读取源系统的全部当前状态 | 仅拉取自上次读取以来的更新和变更 |
| 优点 | 实现简单，极为常见 | 最小化网络流量和目标存储使用 |
| 缺点 | 存储需求高，产生额外网络流量 | 实现复杂 |
| 示例 | Airbyte 对 Google Sheet 使用全量快照 | CDC 风格的增量同步 |

### 3. 基于文件的导出与摄取

数据常通过文件在数据库和系统之间移动，属于 **Push 模式**。数据导出和预处理在源系统端完成。

与直接数据库连接相比的优势：避免直接暴露后端系统（安全考虑），源端完全控制数据预处理和导出过程。

常见推送方式：对象存储、SFTP（安全文件传输协议）、EDI（电子数据交换）、SCP（安全复制）。

### 4. ETL vs ELT 详解

**ETL**：Extract → Transform → Load。先转换后存储。数据经过清洗、标准化、业务逻辑建模后推送到数据仓库。适用于传统场景（存储昂贵、需要严格 schema）。

**ELT**：Extract → Load → Transform。原始数据直接加载到数据仓库的 staging 区域，仓库利用强大的计算能力在内部完成转换。适用于现代云仓库（Snowflake, BigQuery, Redshift）。

### 5. 插入、更新与批次大小

批处理系统在执行大量小批次操作时通常表现不佳。关键要素：理解数据存储的适当更新模式（行式数据库适合单行操作，列式数据库不适合创建大量小文件），了解工具的限制和特性（某些技术专为高插入率设计）。

### 6. 数据迁移

大多数数据系统在批量移动数据时性能最佳。文件/对象存储是极佳的中间传输阶段。核心挑战是将数据管道连接从旧系统切换到新系统。

---

## 第四部分：流式摄取设计（Stream Ingestion Considerations）

### 1. Schema Registry（Schema 注册中心）

在流式数据中，每条消息都有 schema，且 schema 可能在生产者和消费者之间演化。Schema Registry 是用于维护 schema 和数据类型完整性的元数据仓库，可追踪 schema 版本和历史，描述消息的数据模型以保证生产者/消费者之间一致的序列化/反序列化。

### 2. Schema 演化

字段可能被添加或移除，值类型可能改变（如 string → integer）。Schema 演化可能对管道和下游产生意外影响（如 IoT 设备固件更新新增字段）。

**解决方案**：使用 Schema Registry 版本化 schema 变更，使用死信队列（Dead-Letter Queue）处理错误，主动与上游利益相关方沟通潜在 schema 变更。

### 3. 迟到数据（Late-Arriving Data）

事件数据可能延迟到达（如 IoT 设备因网络问题导致消息延迟）。**关键原则**：不要假设摄取时间或处理时间等于事件时间。**解决方案**：设置截止计时器，超时后迟到的数据不再被处理。

### 4. 消息交付语义（Message Delivery Semantics）

| 语义 | 含义 | 适用场景 |
|------|------|----------|
| **Exactly Once** | 消息恰好交付一次，确认后不再重发 | 必须避免重复（如 Apache Kafka），需要复杂追踪机制 |
| **At-Least Once** | 消息至少交付一次，可能重复 | 可以处理重复的场景 |
| **At-Most Once** | 消息最多交付一次，可能丢失 | 低延迟优先于数据完整性，数据丢失可接受 |

### 5. 排序、多次交付与消息重放

流平台通常基于分布式系统，消息可能乱序或多次交付。

**消息重放（Message Replay）**：允许消费者请求历史中某个时间范围的消息，回退到特定时间点。在需要重新摄取特定时间范围数据时非常有用。

**消息大小**：需确保流框架能处理预期的最大消息大小。

### 6. TTL（Time to Live）

TTL = 事件记录的最大保留时间。已确认但未在 TTL 内被摄取的事件会自动消失。

TTL 过短（毫秒/秒级）→ 大多数消息在处理前就消失。TTL 过长（数周/月）→ 大量未处理消息积压，等待时间过长。

TTL 有助于减少背压（backpressure）和事件摄取管道中不必要的事件量。

### 7. 错误处理与死信队列（Dead-Letter Queue）

某些事件可能无法成功摄取（发送到不存在的 topic、大小超限、TTL 过期）。无法摄取的事件被路由到**死信队列**进行后续检查和处理。

```
Producer → [Good Event] → Consumer
         → [Bad Event]  → Dead-Letter Queue
```

---

## 第五部分：数据转换实践（ELT 中的 T — dbt + Snowflake）

### 1. Airbyte 同步机制回顾

Airbyte 连接建立后，默认每 24 小时自动同步一次（可调为每小时）。也可手动点击 "Sync Now" 触发即时同步。修改同步频率也会触发一次同步。

同步完成后，数据自动从源（Google Sheet）→ 经 Airbyte 摄取 → 加载到 Snowflake 数据仓库的目标表中。Trial 账户同步速度较慢。

### 2. Airbyte → Snowflake 连接配置要点

**Host 格式**：推荐使用 `orgname-accountname.snowflakecomputing.com`。Account ID 已是 Snowflake 的 legacy 格式。获取方式：在 Snowflake 中执行 `account_details.sql` 查询 `CURRENT_ACCOUNT_NAME()` 和 `CURRENT_ORGANIZATION_NAME()`。

**Chrome 自动填充陷阱**：Chrome 可能自动将保存的密码填入 Airbyte 配置的 passphrase 字段。必须展开 "Optional Fields"，确保 passphrase 字段为空（我们未使用带 passphrase 的 PEM 密钥）。

### 3. Snowflake 配置

**仓库创建**关键参数：`WAREHOUSE_SIZE = XSMALL`（小数据量足够），`WAREHOUSE_TYPE = STANDARD`，`AUTO_SUSPEND = 60`（60 分钟不活动后挂起以节省费用），`AUTO_RESUME = TRUE`（执行 SQL 查询时自动恢复），`INITIALLY_SUSPENDED = TRUE`。

**大小写问题**：Snowflake 默认将所有标识符名称转为大写。如果要保留原始大小写，必须用双引号包裹。因此 Airbyte 配置中的数据库名、仓库名、schema 名建议全部使用大写。

**数据仓库 vs 数据库**：数据仓库是数据库的集合。一个数据仓库对应一个数据管道的所有数据源；不同管道可配置不同仓库。

### 4. dbt 安装与配置

**环境搭建**：

```bash
conda create -n p4-env python=3.12
conda activate p4-env
pip install snowflake-connector-python dbt-snowflake dbt-core
```

**dbt 初始化**：

```bash
dbt init p4_survey_pipeline
```

配置流程中选择 Snowflake，输入 account（`orgname-accountname`，不需要 `.snowflakecomputing.com` 后缀）、username、keypair 认证、私钥路径、role、warehouse、database、schema。

**passphrase 处理**：dbt 强制要求输入 passphrase（不能留空），需先输入 `none`，然后编辑 `~/.dbt/profiles.yaml` 删除 passphrase 那一行。

**验证连接**：`dbt debug` 确认 dbt 与 Snowflake 连接成功。

### 5. dbt 项目结构

```
p4_survey_pipeline/
├── models/          ← SQL 转换文件 + YAML 配置
│   ├── sources.yaml
│   ├── schema.yaml  (可选，用于文档)
│   └── transformed_survey.sql
├── seeds/           ← 额外 CSV 文件
├── tests/
├── macros/
├── data/
└── dbt_project.yml
```

### 6. sources.yaml 配置

```yaml
version: 2
sources:
  - name: airbyte_data
    database: AIRBYTE_DATABASE
    schema: AIRBYTE_SCHEMA
    tables:
      - name: survey
```

- `name` 是给 source 取的别名，后续 SQL 中通过 `source('airbyte_data', 'survey')` 引用
- dbt 会自动处理大小写转换（即使 Snowflake 中是大写 `SURVEY`，dbt 中用小写 `survey` 也能正确访问）

### 7. 编写 dbt 转换模型

文件名即为输出 view/table 的名称。示例 `transformed_survey.sql`：

```sql
WITH raw_survey AS (
    SELECT * FROM {{ source('airbyte_data', 'survey') }}
),
transformed_survey AS (
    SELECT
        {{ adapter.quote("what_is_your_favorite_season_of_the_year") }} AS favorite_season,
        {{ adapter.quote("do_you_own_a_vr_headset") }} AS owns_vr,
        {{ adapter.quote("email") }} AS email
    FROM raw_survey
)
SELECT * FROM transformed_survey
```

**关键语法**：`{{ adapter.quote("column_name") }}` — 因为 dbt 和 Snowflake 的引号格式不同，需要用这个宏来正确转换列名引号。

**转换动机**：Google Form 的问题名称冗长（如 `what_is_your_favorite_season_of_the_year`），Airbyte 只做基本的 SQL 合规处理（替换空格为下划线、去除特殊字符），但列名仍然过长。dbt 将其转换为简洁的名称（如 `favorite_season`），方便后续 SQL 查询。

### 8. 运行 dbt 转换

```bash
cd p4_survey_pipeline   # 必须在项目根目录
dbt run                 # 执行转换
```

dbt 默认创建 **View**（而非 Table）。执行后在 Snowflake 的 Catalog → Views 下可看到新的 `transformed_survey` 视图。

**常用 dbt 命令**：`dbt init` — 初始化项目，`dbt debug` — 调试连接，`dbt run` — 执行转换模型。

### 9. Jupyter Notebook 连接 Snowflake

```python
from cryptography.hazmat.primitives.serialization import load_pem_private_key

# 加载私钥
with open("/path/to/rsa_key.p8", "rb") as key_file:
    private_key = load_pem_private_key(key_file.read(), password=None)

import snowflake.connector
conn = snowflake.connector.connect(
    user="your_username",
    account="orgname-accountname",
    private_key=private_key
)
cur = conn.cursor()
cur.execute("USE DATABASE AIRBYTE_DATABASE")
cur.execute("USE SCHEMA AIRBYTE_SCHEMA")
cur.execute("SELECT * FROM SURVEY")
```

可直接访问原始表和 dbt 创建的 View。

### 10. 提取列名的 SQL 查询

```sql
SELECT COLUMN_NAME
FROM AIRBYTE_DATABASE.INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = 'AIRBYTE_SCHEMA'
  AND TABLE_NAME = 'SURVEY'
ORDER BY ORDINAL_POSITION;
```

### 11. 安全提醒

如果使用用户名/密码认证，在 P4 提交时务必使用 Linux 命令删除包含密码的行，避免在 Gradescope 提交中泄露密码。Keypair 认证更安全，因为只有自己持有私钥。Airbyte 配置页面默认隐藏私钥内容。
