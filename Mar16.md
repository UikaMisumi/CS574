# CS574 讲义笔记：Elasticsearch 聚合/地理查询/Kibana & 数据生成/摄取

> 讲师：Meenakshi Syamkumar | SP2026  
> 来源：两次课堂录像 + 幻灯片

---

## 第一部分：Elasticsearch 聚合、地理查询与 Kibana

### 1. 聚合（Aggregations）概览

聚合查询通常不需要返回原始文档，因此一般设置 `"size": 0` 以减少输出杂乱。

聚合分为两大类：

- **Metric Aggregation（度量聚合）**：执行统计计算，如 `min`、`max`、`avg`、`value_count`、`cardinality` 等。
- **Bucket Aggregation（桶聚合）**：将文档分组到不同的桶中，包括 `terms`、`histogram`、`date_histogram` 等。

**关键规则**：大多数聚合操作要求使用 **keyword 版本**的字段（即原始未分词的数据），不能使用 text 类型字段。text 字段会被分词（tokenize），不适合聚合和排序操作。

### 2. Metric Aggregation 示例

**value_count**：统计某字段的非空值数量。

```json
{
  "query": { "match_all": {} },
  "size": 0,
  "aggs": {
    "total_restaurants": {
      "value_count": {
        "field": "DBA.keyword"
      }
    }
  }
}
```

**cardinality**：返回某字段的唯一值个数（类似 SQL 中的 `COUNT(DISTINCT ...)`）。

```json
"aggs": {
  "unique_cuisines": {
    "cardinality": {
      "field": "cuisine_description.keyword"
    }
  }
}
```

- 与 `terms` 的区别：`cardinality` 只返回唯一值的数量（如 76），`terms` 返回每个唯一值对应的文档计数。

### 3. Bucket Aggregation 示例

#### 3.1 terms（按唯一值分组）

```json
"aggs": {
  "cuisine_count": {
    "terms": {
      "field": "cuisine_description.keyword",
      "size": 20
    }
  }
}
```

- 默认返回 top 10 个桶；通过 `size` 可调整为 top N。
- 结果按文档计数降序排列。
- 响应结构：`aggregations → <字段名> → buckets → [{key, doc_count}, ...]`

#### 3.2 histogram（按数值区间分桶）

```json
"aggs": {
  "score_distribution": {
    "histogram": {
      "field": "score",
      "interval": 5
    }
  }
}
```

- 左闭右开区间：[0,5), [5,10), …
- 适用于数值型字段（不需要 `.keyword`）。

#### 3.3 date_histogram（按时间分桶）

**前提**：日期字段必须是 `date` 类型。如果原始数据中日期是字符串，需要**重新索引**并显式指定映射：

```python
es.indices.create(index="updated_nyc_index_v2", mappings={
    "properties": {
        "inspection_date": {"type": "date", "format": "MM/dd/yyyy"},
        "grade_date": {"type": "date", "format": "MM/dd/yyyy"},
        "record_date": {"type": "date", "format": "MM/dd/yyyy"}
    }
})
```

查询示例（按月统计检查次数）：

```json
"aggs": {
  "monthly_inspections": {
    "date_histogram": {
      "field": "inspection_date",
      "calendar_interval": "month",
      "format": "yyyy-MM"
    }
  }
}
```

- `calendar_interval`：可取 `year`、`month`、`day` 等。
- `fixed_interval`：精确持续时间如 `7d`、`24h`。
- `format` 控制桶标签的显示格式。

#### 3.4 嵌套聚合（Nested Aggregations）

在桶聚合的结果上再执行度量聚合（类似 SQL 中 `GROUP BY + AVG/MAX`）：

```json
"aggs": {
  "top_cuisines": {
    "terms": {
      "field": "cuisine_description.keyword",
      "size": 5
    },
    "aggs": {
      "avg_score": { "avg": { "field": "score" } },
      "max_score": { "max": { "field": "score" } }
    }
  }
}
```

### 4. 访问嵌套字段（Dot Notation）

与 MongoDB 语法一致，使用 `.` 访问子文档字段：

```json
{ "match": { "user.first": "Maria" } }
```

### 5. Nested Query 类型（数组中的嵌套文档查询）

**问题**：Elasticsearch 默认会将嵌套对象数组扁平化为单一值列表，丢失对象间的边界。

**解决方案（两步）**：

1. **创建索引时声明 nested 类型映射**：

```python
es.indices.create(index="test-index", mappings={
    "properties": {
        "employee": {"type": "text"},
        "skills": {
            "type": "nested",
            "properties": {
                "name": {"type": "text", "fields": {"keyword": {"type": "keyword"}}},
                "level": {"type": "text", "fields": {"keyword": {"type": "keyword"}}}
            }
        }
    }
})
```

2. **使用 nested query**：

```json
{
  "query": {
    "nested": {
      "path": "skills",
      "query": {
        "bool": {
          "must": [
            {"match": {"skills.name": "Python"}},
            {"match": {"skills.level": "expert"}}
          ]
        }
      }
    }
  }
}
```

- 这保证了两个条件匹配的是**同一个嵌套文档**内部的字段，而不是跨嵌套文档匹配。

### 6. Highlighting（高亮搜索结果）

在大段文本搜索中，高亮可标记匹配的部分：

```json
{
  "query": { "match": { "cuisine_description": "Mexican" } },
  "_source": ["DBA", "cuisine_description"],
  "highlight": {
    "fields": {
      "cuisine_description": {
        "pre_tags": ["<strong>"],
        "post_tags": ["</strong>"]
      }
    }
  }
}
```

- 默认标签为 `<em>`。
- 高亮的是字段的**值**，不是字段名。
- 可为不同字段配置不同的高亮标签。

### 7. 地理查询（Geo Queries）

#### 7.1 创建 Geo Index

需要将经纬度定义为 `geo_point` 类型：

```python
es.indices.create(index="nyc_restaurants_geo", body={
    "mappings": {
        "properties": {
            "location": {
                "type": "geo_point",
                "properties": {
                    "lat": {"type": "float"},
                    "lon": {"type": "float"}
                }
            }
        }
    }
})
```

可通过 reindex API 从现有索引迁移数据，使用脚本将 latitude/longitude 映射为 location 字段。

#### 7.2 geo_distance 查询

```json
{
  "query": {
    "geo_distance": {
      "distance": "5km",
      "location": [<经度>, <纬度>]
    }
  }
}
```

- Elasticsearch 可直接用 `km`，MongoDB 需要用米。
- location 值的格式是 `[longitude, latitude]`。

### 8. Kibana 操作

#### 8.1 访问与登录

- 端口：5601（需建立 SSH 隧道）
- 用户名密码与 Elasticsearch 相同（用户名：elastic）

#### 8.2 创建 Data View

Kibana 需要先创建数据视图（Data View）来连接 Elasticsearch 索引：

1. 搜索 "Data View" → Create Data View
2. 输入索引名称/模式 → 命名 → Save

#### 8.3 Maps 可视化

- **添加图层**：Add Layer → Documents → 选择 Data View → Add and Continue
- **Fit to Data**：自动缩放到数据范围
- **过滤**：在图层的 Filtering 区域设置筛选条件，如 `boro.keyword: "Manhattan"` 或 `boro.keyword: ("Queens" OR "Staten Island")`
- **样式设置**：
  - Fill Color：可设为 solid（固定）或 by value（按字段值着色，如按 score）
  - Symbol Size：可按值设定
  - Label：可按字段值显示（如餐厅名 `DBA.keyword`）
- **聚类显示**：Add Layer → Clusters → 支持圆形/网格/六边形表示
- **距离工具**：使用 Draw Distance 工具可在地图上画圆筛选指定半径内的数据

#### 8.4 Discover 功能

在 Discover 中可搜索文档并复制其 JSON 数据（包含 geo_point 信息），用于调试或提交。

#### 8.5 数据上传

新版 Kibana 不再直接支持 JSON 上传，仅支持 NDJSON。可选择：将 JSON 转为 NDJSON 后上传，或通过 Elasticsearch 索引后创建 Data View 访问。

---

## 第二部分：数据生成、源系统与数据摄取

### 1. 数据工程生命周期（Data Engineering Lifecycle）

完整流程：**Generation → Ingestion → Transformation → Serving → Analytics / ML / Reverse ETL**

底层贯穿的支撑要素（Undercurrents）：Security、Data Management、DataOps、Data Architecture、Orchestration、Software Engineering。

Storage 贯穿 Ingestion → Transformation → Serving 各阶段。

### 2. 数据科学需求层次（Data Science Hierarchy of Needs）

类比马斯洛需求金字塔，90% 的精力花在底层：

| 层级 | 内容 |
|------|------|
| 顶层 | AI、深度学习 |
| 学习/优化 | A/B 测试、简单 ML |
| 聚合/标注 | 分析、指标、特征工程 |
| 探索/转换 | 数据清洗、异常检测 |
| 移动/存储 | 可靠数据流、ETL、存储 |
| 底层（采集） | 日志、传感器、外部数据 |

### 3. 数据的创建方式

- **模拟数据（Analog）**：语音、手写、演奏乐器
- **数字数据（Digital）**：
  - 由模拟转换而来（如语音转文字）
  - 数字系统原生产生（如信用卡交易、订单记录）

### 4. 源系统（Source Systems）类型

| 源系统 | 说明 |
|--------|------|
| **Files** | 结构化（CSV, Excel, 关系数据库）、半结构化（JSON, HTML, XML）、非结构化（TXT） |
| **APIs** | 系统间标准化数据交换方式（如 REST API） |
| **OLTP** | 面向事务处理，行式存储，支持高速单条记录读写，遵循 ACID 原则 |
| **OLAP** | 面向分析处理，列式存储，支持大规模分析查询 |
| **CDC（Change Data Capture）** | 捕获数据变更事件（insert/update/delete），生成事件流供下游处理 |
| **Logs** | 记录**系统事件**（区别于 CDC 的数据变更），如流量、使用模式、操作系统/应用/服务器级别变化 |
| **Database Logs** | 预写日志（WAL），二进制格式，用于数据库恢复与持久性保证 |
| **CRUD** | 基本操作模式：Create → Read → Update → Delete |
| **Insert-Only** | 不更新旧记录，每次变更插入带时间戳的新记录。优点：保留历史记录；缺点：数据量大、查询慢 |

**CDC vs Logs 的区别**：CDC 关注**数据**的变化；Logs 关注**系统**的变化。

### 5. 数据管理影响因素

- **Data Governance**：数据归属权决定访问控制和保留策略
- **Data Quality**：重复记录、缺失值、格式不一致等问题需要持续监控
- **Schema**：各数据源的 schema 可能独立演化，需要版本管理
- **Master Data Management (MDM)**：多数据源冲突时建立单一权威版本
- **Privacy & Ethics**：PII 保护、用户同意、数据匿名化、数据血缘追踪
- **Regulatory**：遵守 HIPAA、GDPR 等法规

### 6. 数据管道（Data Pipelines）

数据管道 = 将数据从源系统移动到最终分析系统的端到端组合，包含四个核心组件：

1. **Data Ingestion**（从源系统获取数据）
2. **Data Processing / Integration**（清洗、转换）
3. **Data Storage**（存储组织）
4. **Data Analysis & Visualization**

P4 项目将构建端到端数据管道。

### 7. 数据摄取（Data Ingestion）

Data Ingestion = 将数据从源系统移动到下一阶段（存储或预处理）的过程。

#### 7.1 ETL vs ELT

| | ETL | ELT |
|---|---|---|
| 流程 | Extract → Transform → Load | Extract → Load → Transform |
| 历史背景 | 存储昂贵 + 传统数据库需要严格 schema | 云存储便宜 + 云数据仓库计算能力强 |
| 适用场景 | 需预处理、schema 严格 | 可存储原始数据、schema-on-read |
| 代表工具 | — | Snowflake, BigQuery, Redshift |

**P4 使用 ELT 模式**。

#### 7.2 摄取设计关键考量

- **用途**：下游分析需求是什么？
- **复用性**：能否复用已有数据而非反复摄取？
- **目的地**：存储在哪？（S3 / Snowflake / Databricks）
- **更新频率**：多久更新一次？
- **数据量**：预期规模多大？
- **格式**：下游系统能接受什么格式？
- **质量**：是否需要清洗？
- **流式预处理**：是否需要 in-flight transformation？

#### 7.3 Bounded vs Unbounded Data

- **Unbounded**：持续或零散产生的事件流，无固定边界
- **Bounded**：按某种边界分桶
  - 时间：小时/天/周批次
  - 计数：每 N 个事件
  - 大小：每 X GB
  - 会话/地理/语义等

#### 7.4 摄取频率

| 类型 | 速度 | 示例 |
|------|------|------|
| Batch | 慢（年/天） | 年度税务数据搬运 |
| Micro-batch | 中等 | 定期小批量处理 |
| Real-time / Streaming | 快 | IoT 传感器 → Kafka/Kinesis |

- "Real-time" 加引号，因为总存在延迟。
- 流式架构可以轻松转换为批处理（反之不然）。
- 批处理在下游分析中仍然非常普遍。

#### 7.5 同步 vs 异步摄取

- **同步**：源 → 摄取 → 存储紧密耦合。某一环节故障会导致整条管道瘫痪。
- **异步**：各阶段独立运行，事件级解耦。例如：App → Kinesis Stream → Apache Beam → Kinesis Stream → Firehose → S3。上游故障不会立即影响下游。

#### 7.6 其他设计要素

- **序列化/反序列化**：源端编码、目标端解码，需确保两端兼容
- **吞吐量与可扩展性**：设计系统支持弹性伸缩和突发缓冲
- **可靠性与持久性**：高可用 + 数据不丢失/不损坏，需权衡冗余成本
- **Payload 特征**：格式（CSV/Parquet/JSON）、形状（表格/图片/音频）、大小（是否需压缩/分块）、Schema、元数据
- **Push vs Pull**：
  - Push：源系统主动推送到目标
  - Pull：目标系统从源拉取
- **Polling 模式**：目标系统定期查询源系统是否有变更，有则拉取

### 8. P4 项目预告

使用 **Airbyte**（摄取）+ **Snowflake**（存储）+ **dbt**（转换）构建 ELT 数据管道。需创建 Airbyte Cloud 和 Snowflake Cloud 账户。
