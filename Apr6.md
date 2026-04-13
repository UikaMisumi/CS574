# CS574 讲义笔记（续二）：EDA、数据填补/插值、相关性分析

> 讲师：Meenakshi Syamkumar | SP2026  
> 来源：三次课堂录像 SRT（EDA、Imputation & Interpolation、Correlation）

---

## 第六部分：探索性数据分析（EDA）

### 1. EDA 定义与目标

EDA（Exploratory Data Analysis）是深入理解数据集内容、创建假设、为预测分析做数据准备的过程。

四大核心技术：**可视化**（bar plot、histogram、line plot 等，理解分布和列间关系）、**汇总统计**（mean、median、mode、std、correlation）、**异常值检测**（偏离数据正常模式的记录，如大离群值会扭曲 mean 计算，median 受影响更小）、**结构评估**（数据类型、约束检查、缺失值识别）。

**关键建议**：永远不要仅凭数据集描述信任第三方数据，必须自己做 EDA 验证。

### 2. 数据集：Retail Rocket Recommender System（Kaggle）

四个 CSV 文件：`category_tree.csv`（category_id, parent_id）、`events.csv`（timestamp, visitor_id, event, item_id, transaction_id）、`item_properties_part1/2.csv`（timestamp, item_id, property, value）。

事件类型三种：`view`（浏览）、`addtocart`（加购）、`transaction`（购买）。绝大多数事件是 view 类型。

### 3. Pandas 核心操作速查

#### 时间戳转换

```python
events["event_datetime"] = pd.to_datetime(events["timestamp"], unit="ms")
events["event_date"] = events["event_datetime"].dt.date
```

- 计算机时间从 1970-01-01 开始，timestamp 是毫秒数
- `.dt.date` 只提取日期部分

#### 唯一值与计数

```python
events["event"].unique()       # 返回唯一值数组
events["item_id"].nunique()    # 返回唯一值个数
events["event"].value_counts() # 每个唯一值的出现次数，降序
```

#### GroupBy

```python
# 多列分组 + 聚合
grouped = events.groupby(["event_date", "item_id", "event"]).size() \
    .reset_index(name="event_count")
```

- `groupby()` 返回 DataFrameGroupBy 对象，需链接聚合方法（`size()`, `mean()`, `sum()` 等）
- 默认返回 Series（grouped index），用 `reset_index(name=...)` 转为 DataFrame 更易读
- 单列分组可直接传字符串，多列传 list
- 也可传 Series 作为分组参数

#### 筛选子集

```python
view_events = grouped[grouped["event"] == "view"]  # 布尔索引筛选
```

#### 排序与 Top-N

```python
top_items = view_events.sort_values(by="event_count", ascending=False).head(10)
```

#### 平均事件数（per visitor）

```python
events.groupby("visitor_id").size().mean()
```

### 4. 可视化

```python
import matplotlib.pyplot as plt

# Bar plot
series.plot(kind="bar", color="skyblue")
plt.title("Distribution of Event Types")
plt.xlabel("Event Type")
plt.ylabel("Frequency")
plt.show()

# Histogram
series.plot(kind="hist", bins=30)

# Line plot（时间序列）
daily_counts.plot(kind="line", title="Daily Events")
plt.xticks(rotation=45)  # 旋转日期标签避免重叠
```

**P5 要求**：所有图表必须 publication-worthy — 有标题、x/y 轴标签、图例，任何人仅看图即可理解全部信息。

---

## 第七部分：数据填补（Imputation）与插值（Interpolation）

### 1. NaN 值的根源

Pandas 中 NaN 是浮点类型。当 `read_csv` 读取含缺失值的整数列时，自动推断为 float 类型。这就是为什么 `category_tree` 中 `parent_id` 列显示为 float 而非 int。

### 2. 类型转换与 NaN 处理三种方案

直接 `.astype(int32)` 会报 `IntCastingNaNError`。解决方案：

| 方案 | 方法 | 行数变化 | 说明 |
|------|------|---------|------|
| **填充占位值** | `fillna(-1).astype("int32")` | 不变 (1669) | 需确保占位值不与真实数据冲突 |
| **删除缺失行** | `dropna(subset=["parent_id"]).astype("int32")` | 减少 (1644) | 丢失数据 |
| **Nullable Integer** | `.astype("Int32")` （大写 I） | 不变 (1669) | 支持 NaN 的整数类型 |

### 3. 相关 Pandas 方法

```python
series.notnull()   # 布尔 Series，非空为 True
df.dropna(subset=["col"])  # 删除指定列含 NaN 的行
series.fillna(value)       # 用指定值填充 NaN
df.copy()          # 浅拷贝
```

### 4. 数据填补（Imputation）技术

**定义**：用替代值替换缺失值/NaN 的过程。

| 方法 | 代码 | 说明 |
|------|------|------|
| **占位值** | `fillna(-1)` | 简单但需确认不冲突 |
| **前向填充 (ffill)** | `df.ffill()` | 用前一个值填充；首位缺失则无法填 |
| **后向填充 (bfill)** | `df.bfill()` | 用下一个值填充；末位缺失则无法填 |
| **最小/最大值** | `fillna(df["sales"].min())` | — |
| **均值** | `fillna(df["sales"].mean())` | 受离群值影响 |
| **中位数** | `fillna(df["sales"].median())` | 更鲁棒 |
| **众数** | `fillna(df["sales"].mode().iloc[0])` | 仅适用于有重复值的数据；mode() 返回 Series 需索引 |
| **预测 (MVP)** | ML 模型预测 | 课程不涉及，可参考 CS540/CS760 |

**bfill 记忆法**：B 描述的是 fill（填充）的方向——向后填，即取下一个值。连续多个缺失时，bfill 会用最近的非空值填充所有。

**众数注意**：`mode()` 返回 Series 而非标量（可能有多个众数），需 `.iloc[0]` 或 `.loc[0]` 提取。对连续数据（无重复值）无法使用。

### 5. 数据插值（Interpolation）

**定义**：一种特殊的 imputation 技术，通过拟合曲线估计缺失值。适用于有序/时间序列数据，假设缺失值位于已知值之间。

**不适用场景**：已知值之间存在大间隔、缺失值完全随机 (MCAR)、非数值/分类数据。

#### 线性插值

```python
df["sales"].interpolate(method="linear")
```

假设缺失点沿两个已知点之间的直线分布。适用于变化渐进/线性关系的数据。

#### 多项式插值

```python
df["sales"].interpolate(method="polynomial", order=2)
```

用多项式曲线拟合已知点来估计缺失值。`order=2` 为二次多项式（抛物线）。

**关键洞察**：当两个已知点之间只有一个缺失点时，二次多项式只能用两个点拟合，退化为线性——结果与线性插值完全相同。多项式插值在非线性数据上表现更好，拟合更平滑。

---

## 第八部分：相关性分析（Correlation）

### 1. 相关性定义

两个变量相关 = 一个变量的变化与另一个变量的变化存在可预测的关联。

相关系数范围 **[-1, +1]**：+1 = 完全正相关，-1 = 完全负相关，0 = 无相关。

### 2. 三种相关系数

| 类型 | 适用场景 | 说明 |
|------|---------|------|
| **Pearson** | 线性关系 | 最常用；度量线性强度和方向 |
| **Spearman** | 单调但非线性关系 | 基于秩（rank）；适合有序但非严格线性的数据 |
| **Kendall-Tau** | 小样本、有序数据 | 基于一致/不一致对 |

```python
series_a.corr(series_b, method="spearman")  # 默认 pearson
series_a.corr(series_b, method="kendall")
```

- 必须在 Series 上调用，不能直接 `df.corr()`（那是对整个 DataFrame）
- 需提取两个 Series 再调用

### 3. 数据合并（Merge / Join）

```python
# 方式一：pd.merge 函数
merged = pd.merge(df_a, df_b, on="item_id", how="inner")

# 方式二：DataFrame 方法
merged = df_a.merge(df_b, on="item_id", how="inner")
```

两种写法等价。`how` 参数支持 `inner`, `left`, `right`, `outer`。

### 4. OLS 回归趋势线（statsmodels）

```python
import statsmodels.api as sm

X = sm.add_constant(clean_df["view_count"])  # 添加截距项
model = sm.OLS(clean_df["addtocart_count"], X).fit()
slope = model.params["view_count"]
intercept = model.params["const"]

# 绘制趋势线
x_line = np.linspace(clean_df["view_count"].min(), clean_df["view_count"].max())
y_line = intercept + slope * x_line
plt.scatter(clean_df["view_count"], clean_df["addtocart_count"])
plt.plot(x_line, y_line, color="red")
```

- `sm.add_constant()` 必须手动调用（OLS 不自动添加截距）
- `model.params["const"]` = 截距, `model.params["<column>"]` = 斜率
- P5 要求使用 statsmodels（非 Plotly）手动计算 slope/intercept

### 5. Plotly 可视化

```python
import plotly.express as px

# 散点图 + OLS 趋势线
fig = px.scatter(df, x="view_count", y="addtocart_count", trendline="ols")
fig.write_html("scatter.html")  # 保存为 HTML（JupyterLab 中需 SCP 到本地浏览器查看）

# 多系列折线图（按 event 类型着色）
fig = px.line(grouped_df, x="event_date", y="event_count",
              color="event", title="Event Counts Over Time")
```

**注意**：当不同事件类型的量级差异大（如 view >> transaction）时，建议分开绘制。

### 6. 合成数据生成（NumPy）

```python
np.random.seed(639)
dates = pd.date_range(start="2024-01-01", periods=15, freq="D")
sales = np.random.normal(loc=200, scale=30, size=len(dates))
sales[::5] = np.nan  # 每5个值设为缺失
df = pd.DataFrame({"date": dates, "sales": sales})
```

- `np.random.seed()` 固定随机种子保证可复现
- `np.random.choice(values_list, size=15)` 从列表随机选取（适合众数场景）
