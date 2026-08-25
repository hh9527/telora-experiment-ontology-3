# 查询设计者教程（Ent-1 公共查询面）

本文面向不懂物理模型的查询设计者。你只需要了解**业务词汇**、**Request
形状**和**筛选值规范**，不需要知道表名、列名、别名、join 路径或 SQL 写法。
本教程不针对任何具体分析题面预写完整答案，只说明如何组合一个合法的查询请求。

## 1. 你能问什么

这个查询面回答**业务问题**，例如：

- 某类订单一共创建了多少？
- 按月份、客户分层、发货区域看订单数量分布？
- 只看某个客户分层 / 某个区域的订单？

可用的**指标**（Measure）：

| 指标 | 语义 |
| --- | --- |
| `OrdersCreated` | 创建的订单数量 |
| `DeliveredPackages` | 已交付包裹数量 |
| `UnitsShipped` | 发货商品条目数量 |

可用的**维度**（Dimension）：

| 维度 | 语义 |
| --- | --- |
| `OrderMonth` | 订单所在月份，值格式见 §4 |
| `CustomerTier` | 客户分层，值见 §4 |
| `OriginRegion` | 发货来源区域，值见 §4 |
| `CarrierName` | 承运商名称 |
| `ServiceName` | 服务水平名称 |
| `ProductCategory` | 商品类别 |
| `DeliveryException` | 交付异常（词汇中存在，但**不可用于请求**，见 §7） |

## 2. Request 形状

一个 Request 由五部分组成：

```text
Request {
  measures:   要统计的指标（至少一个）
  dimensions: 要按哪些维度分组（可选）
  filters:   要筛选哪些维度（可选，有序）
  ordering:  如何排序（可选，有序；只能引用本请求已选择的投影）
  limit:     Top N 正整数（可选）
}
```

### 筛选（Filter）

```text
Filter {
  dimension: 维度（如 'OrderMonth）
  op:        'Eq / 'Ge / 'Le
  value:     参数化筛选值
}
```

- `'Eq`、`'Ge`、`'Le` 均可用；文本维度按字典序比较。
- 值永远是参数化的，不会拼进 SQL 文本。
- 筛选维度可以不出现在分组中，但必须是通过领域能力授权的维度。

### 排序（Order）

```text
Order {
  target:    'Measure(指标) 或 'Dimension(维度)
  direction: 'Asc / 'Desc
}
```

排序**只能引用本请求已经选择的投影**（已在 `measures` 或 `dimensions` 中出现
的指标/维度）。`'Measure(...)` 与 `'Dimension(...)` 用封闭变体区分，不接收
任意表达式。

### Top N（limit）

`limit` 是可选正整数；`'Some(n)` 取前 n 项，`'None` 不限制。非正整数会被拒绝。

## 3. 筛选值（Filter.value）类型

`Filter.value` 使用参数化值类型 `Val`，其公共变体与适用范围如下：

| 变体 | 适用维度 | 示例 |
| --- | --- | --- |
| `'String(String)` | 文本维度（本查询面的可筛选维度全部是文本） | `'String("2026-04")` |
| `'Int(Int)` | 数值维度（当前可筛选维度未使用） | `'Int(3)` |
| `'Float(Float)` | 数值维度（当前可筛选维度未使用） | `'Float(1.5)` |
| `'Bool(Bool)` | 标志维度（当前可筛选维度未使用） | `'Bool('True)` |

本查询面当前可筛选维度（`OrderMonth`、`CustomerTier`、`OriginRegion`、
`ProductCategory`）均为文本，**筛选值必须使用 `'String(...)`**。值类型与维度
不匹配时请求失败（例如对文本维度传 `'Int`）。筛选值一律进入结果 bindings，
绝不写入 SQL 文本。

## 4. 可筛选维度的值规范

以下规范是**规范 vocabulary**（查询设计者应当按此提交）；出现“示例”字样的
条目表示当前数据的示例值，取值集合不承诺封闭。

### OrderMonth

- **规范格式**：零填充 `YYYY-MM`，例如 `"2026-04"`。只有这个规范格式才能让
  String 字典序与月份顺序一致；不要提交 `"2026-4"` 或带日期的字符串。
- 支持 `'Eq`、`'Ge`、`'Le`。

**月份区间示例（边界包含）**：要取 2026 年 4 月到 6 月（含首尾），使用两个筛选：

```text
{dimension: 'OrderMonth, op: 'Ge, value: 'String("2026-04")},
{dimension: 'OrderMonth, op: 'Le, value: 'String("2026-06")},
```

`Ge "2026-04"` 与 `Le "2026-06"` 组合表达 `2026-04 <= 月份 <= 2026-06`，两个
边界月份都包含在内。

### CustomerTier

- 业务含义：客户分层。当前可用业务值包括（示例）：`"Gold"`、`"Silver"`、
  `"Bronze"`。
- 支持 `'Eq`、`'Ge`、`'Le`（文本字典序）。例如只看 Gold 客户：

```text
{dimension: 'CustomerTier, op: 'Eq, value: 'String("Gold")},
```

### OriginRegion

- 业务含义：发货来源区域。当前可用业务值包括（示例）：`"East China"`（华东）、
  `"North"`、`"South"`、`"West"`。
- 支持 `'Eq`、`'Ge`、`'Le`（文本字典序）。例如只看华东地区：

```text
{dimension: 'OriginRegion, op: 'Eq, value: 'String("East China")},
```

### ProductCategory

- 业务含义：商品类别。能力获准，可筛选（`'Eq`/`'Ge`/`'Le`）；但从订单相关
  指标 grain 只能经 fan-out 到达，相关请求会被拒绝（见 §7）。

## 5. 最小示例

只统计订单数量（不分组、不筛选、不排序）：

```text
{
  measures: ['OrdersCreated],
  dimensions: [],
  filters: [],
  ordering: [],
  limit: 'None,
}
```

按来源区域统计已交付包裹数量，只看 North 区域，按数量降序取前 5：

```text
{
  measures: ['DeliveredPackages],
  dimensions: ['OriginRegion],
  filters: [{dimension: 'OriginRegion, op: 'Eq, value: 'String("North")}],
  ordering: [
    {target: 'Measure('DeliveredPackages), direction: 'Desc},
    {target: 'Dimension('OriginRegion), direction: 'Asc},
  ],
  limit: 'Some(5),
}
```

## 6. 通用组合示例

下面是一个**通用组合示例**：按月份、客户分层和来源区域统计订单数量，筛选
2026 年 1 月到 3 月（含首尾）、Gold 客户、华东地区，按订单数降序并以维度升序
稳定打破并列，取前 10 项：

```text
{
  measures: ['OrdersCreated],
  dimensions: ['OrderMonth, 'CustomerTier, 'OriginRegion],
  filters: [
    {dimension: 'OrderMonth, op: 'Ge, value: 'String("2026-01")},
    {dimension: 'OrderMonth, op: 'Le, value: 'String("2026-03")},
    {dimension: 'CustomerTier, op: 'Eq, value: 'String("Gold")},
    {dimension: 'OriginRegion, op: 'Eq, value: 'String("East China")},
  ],
  ordering: [
    {target: 'Measure('OrdersCreated), direction: 'Desc},
    {target: 'Dimension('OrderMonth), direction: 'Asc},
    {target: 'Dimension('CustomerTier), direction: 'Asc},
    {target: 'Dimension('OriginRegion), direction: 'Asc},
  ],
  limit: 'Some(10),
}
```

要点：

- 月份区间用 `Ge` + `Le` 两个筛选，边界包含；
- 筛选维度可以同时出现在分组中，也可以只筛选不分组；
- 排序先按聚合结果降序，再用已选维度升序稳定打破并列；
- `limit: 'Some(10)` 是正整数 Top N。

## 7. 失败时会发生什么

- 未知或未获准的指标/维度 → 请求失败，无部分 Plan、无 Query。
- 维度/筛选在当前 grain 不可安全到达 → 请求失败。
- 排序引用未请求投影 → 请求失败。
- limit 非正整数 → 请求失败。
- 筛选值类型与维度不匹配（文本维度传 `'Int`）→ 请求失败。

失败是原子的：要么得到完整参数化 Query，要么什么都没有。

**关于 `DeliveryException` 与 `ProductCategory` 的失败示例**：`DeliveryException`
保留在封闭 Dimension vocabulary 中，是为了让未授权的业务意图得到稳定诊断；
它不能用于分组、排序或筛选。`ProductCategory` 能力获准，但订单相关请求无法
安全到达它。例如，请求把 `DeliveryException` 或 `ProductCategory` 放进
`dimensions` 会失败，并且不会产生任何部分结果：

```text
# 以下请求失败（无 Plan、无 Query）：
{
  measures: ['OrdersCreated],
  dimensions: ['DeliveryException],
  filters: [],
  ordering: [],
  limit: 'None,
}
```

## 8. 输出是什么

`lower(Request)` 返回一个参数化 Query：SQL 文本 + 有序 bindings。所有筛选值、
limit 与常量参数都在 bindings 中；同一个 Request 每次产生逐字节相同的结果。
下游可以直接消费该结果（例如交给 SQLite 执行）。

## 9. 与代码对接

- Request 和词汇都是普通 Telora 类型，可用 `std/codec` 编码/解码为 JSON 等
  格式，方便下游程序构造请求。
- 你不需要提交 TypeId、物理表达式或任何内部节点；只需要业务词汇与筛选值。

现在你可以打开 `PUBLIC-QUERY-CONTRACT.md` 查看精确的契约细节。
