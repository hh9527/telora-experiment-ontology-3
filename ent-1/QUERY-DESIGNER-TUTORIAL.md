# 查询设计者教程（QUERY-DESIGNER-TUTORIAL）

本教程面向**不懂物理模型**的查询设计者：你只需要知道业务词汇、请求形状和
组合规则。公共查询面（`ent-1/src/query.telora`）从企业知识中捕获 lowering：
你提交一个 typed Request（可直接用 JSON/codec 构造），得到确定性的 `Query`
（SQL + bindings）。

## 1. 业务词汇

### 指标（measures）

| 指标 | 粒度 | 业务定义 |
| --- | --- | --- |
| `OrdersCreated` | 订单级 | 创建的订单数量 |
| `DeliveredPackages` | 包裹级 | 已交付的包裹数量 |
| `UnitsShipped` | 货品行级 | 已发运的货物件数（货品行数量） |

### 维度（dimensions，业务定义）

| 维度 | 业务定义 |
| --- | --- |
| `OrderMonth` | 订单创建的日历月份（例如 `2026-08`） |
| `CustomerTier` | 下单客户的等级（客户分层） |
| `OriginRegion` | **订单发货仓库所在的区域**（即发货地所在区域） |
| `CarrierName` | 订单所选承运商的名称 |
| `ServiceName` | 订单所选服务等级的名称 |
| `ProductCategory` | 货品行所对应商品的类别 |

### 维度与指标的组合（可达性）

| 维度 | 可与哪些指标组合 |
| --- | --- |
| `OrderMonth` | 订单级、包裹级、货品行级指标 |
| `CustomerTier` | 订单级、包裹级、货品行级指标 |
| `OriginRegion` | 订单级、包裹级、货品行级指标 |
| `CarrierName` | 订单级、包裹级、货品行级指标 |
| `ServiceName` | 订单级、包裹级、货品行级指标 |
| `ProductCategory` | 仅货品行级指标（商品类别需要行级商品信息） |

`DeliveryException` 属于封闭维度词汇，但**未获准任何能力**：任何请求引用它
都会失败。

### 筛选能力

以下维度支持值筛选（`Eq` 等值、`Ge`/`Le` 范围，输入为字符串值）：

- `OrderMonth`（如 `"2026-04"` ~ `"2026-06"`）
- `CustomerTier`（如 `"Gold"`）
- `OriginRegion`（如 `"华东"`）
- `ProductCategory`（如 `"Electronics"`）

`CarrierName`、`ServiceName` 与 `DeliveryException` **没有筛选能力**：把它们
放入 `filters` 会失败。筛选维度可以不出现在分组结果中。

## 2. 请求形状

一个 Request 由五个部分组成：

```text
{
  measures:   [{id: <指标>, subject: {tenant, role}, input: 'None}, ...],
  dimensions: [{id: <维度>, subject: {...}, input: 'None}, ...],
  filters:    [{id: <可筛选维度>, subject: {...}, op: 'Eq|'Ge|'Le, input: <字符串>}, ...],
  ordering:   [{target: 'Measure(<指标>) 或 'Dimension(<维度>), direction: 'Asc|'Desc}, ...],
  limit:      'None 或 'Some(<正整数>),
}
```

- `id` 是业务词汇名（指标/维度）；
- `subject` 是提交者 `{tenant, role}`；
- `input` 对当前获准词汇一律为 `'None`，`filters` 的 `input` 是字符串筛选值；
- `ordering` 的目标必须来自本次请求已经请求的指标或维度；
- `limit` 是正整数（Top N）。

**`ordering` 数组顺序即排序优先级**：第一个条目是主排序键，第二个条目是第一个
打破并列的键，依此类推。例如 `[Dimension(CarrierName) Asc, Measure(OrdersCreated)
Desc]` 表示先按承运商升序，同一承运商内再按订单数降序。

调用 `lower(request)` 得到 `Query`：

```text
lower(Request) -> Query
Query = { sql: String, bindings: Array(Val) }
```

### JSON 形状示例（下游直接使用）

```json
{
  "measures":   [{"id": "OrdersCreated", "subject": {"tenant": "logistics", "role": "analyst"}, "input": "None"}],
  "dimensions": [{"id": "CarrierName", "subject": {"tenant": "logistics", "role": "analyst"}, "input": "None"}],
  "filters":    [{"id": "OrderMonth", "subject": {"tenant": "logistics", "role": "analyst"}, "op": "Ge", "input": {"String": "2026-01"}}],
  "ordering":   [{"target": {"Dimension": "CarrierName"}, "direction": "Asc"}],
  "limit":      5
}
```

## 输入值与绑定值的 JSON 形状

请求输入使用 `Value` 编码，查询输出的 `bindings` 使用 `Val` 编码；它们是两个
不同的具名类型，JSON 形状分别如下。

### Request 输入（`Value` 编码，本 facade 接受的形式）

| JSON | 含义 | 用于 |
| --- | --- | --- |
| `"None"` | 单元形式 | 指标/维度的 `input` |
| `{"String": "..."}` | 字符串标量 | 筛选值（如 `{"String":"2026-01"}`、`{"String":"Gold"}`） |

本领域四个可筛选维度都是字符串类型，因此 `filters` 只接受 `{"String":"..."}`。
`Value` 编码还存在其他标量形式（`{"Int":...}`、`{"Float":...}`、`{"True":...}`/
`{"False":...}`）与复合形式（`{"Array":...}`、`{"Object":...}`、`{"Bytes":...}`
等），但它们与本领域的筛选声明不匹配（种类或非标量），会在 lowering 时被拒绝。

### Query bindings（`Val` 编码）

`bindings` 是 `Val` 的数组，JSON 形状：

| JSON | 含义 |
| --- | --- |
| `{"Int": n}` | 整数绑定（如 substr 字面量 `1`/`7`、`limit` 值） |
| `{"String": "..."}` | 字符串绑定（如筛选值 `"2026-01"`） |
| `{"Float": f}` | 浮点绑定（本领域查询不产生） |
| `{"Bool": b}` | 布尔绑定（本领域查询不产生） |

注意：请求输入 `"None"` 与 `{"String":"..."}` 是同一个 nominal `Value` 编码的
不同 variant；而 `bindings` 使用另一个 nominal `Val` 编码（`Val` 没有 `"None"`
单元形式）。二者只是 `String` variant 的 JSON 形状恰好相同，类型上互不相同。

## 3. 组合规则

1. 至少一个指标；一次请求的所有指标必须位于**同一粒度**。
2. 维度必须能从指标粒度安全到达（见上方组合表）。
3. 只有声明了筛选能力的维度可以出现在 `filters` 中。
4. `ordering` 的目标必须来自本次请求已经请求的指标或维度。
5. `limit` 必须是正整数。
6. 不能引用未获准的词汇（如 `DeliveryException`）。

### 通用示例（不是任何特定题目的答案）

订单级指标 + 通用维度 + 筛选 + 排序 + Top N：

```text
measures:   [OrdersCreated]
dimensions: [CarrierName, ServiceName]
filters:    [OrderMonth >= "2026-01"]
ordering:   [Dimension(CarrierName) Asc]
limit:      5
```

包裹级指标 + 服务维度：

```text
measures:   [DeliveredPackages]
dimensions: [ServiceName]
```

货品行级指标 + 商品维度 + 筛选 + Top N（唯一能到达 `ProductCategory` 的粒度）：

```text
measures:   [UnitsShipped]
dimensions: [ProductCategory]
filters:    [ProductCategory = "Electronics"]
limit:      3
```

## 4. 重复项行为

同一个指标或同一个维度在一个请求中出现多次时，当前行为是**逐项保留**：

- 重复的指标会产生重复的统计列；
- 重复的维度会产生重复的分组项；
- 不会静默去重，也不会报错。

该行为是**确定**的：同一请求重复执行得到完全相同的结果。

## 5. 失败语义

下列任一情况都会**整体失败**，不发布部分 Query、不产生 SQL，失败由 Host
诊断报告（非零退出 + stderr 诊断）：

- 引用了不存在的业务能力；
- 请求了未获准的词汇（如 `DeliveryException`）；
- 一次请求包含不同粒度的指标；
- 维度无法从指标粒度到达；
- 维度只能通过展开更细粒度的明细才能到达（超出当前粒度允许的安全组合）；
- 对没有筛选能力的维度施加筛选；
- 排序目标不是本次请求已请求的指标/维度；
- `limit` 不是正整数。

## 6. 保证

- **确定性**：同一 Request 重复 lowering 得到逐字节相同的 `Query`。
- **参数化**：所有动态值（筛选值、字面量、limit）都位于 `bindings`；`sql` 中
  只有 `?` 占位符。
- **JSON/codec 可用**：Request 与 Query 都可以编码/解码，下游不需要提交任何
  类型标识、表达式或查询节点。
- **单一事实来源**：查询面不保存任何物理知识，lowering 完全来自企业知识
  与公共查询生成器。
- **revision**：规范版本标识固定为 `logistics-ontology-v1`。

## 7. 运行验证

```bash
./bin/telora run query-surface -C ent-1
./bin/telora check @test/query-surface.telora -C ent-1
```
