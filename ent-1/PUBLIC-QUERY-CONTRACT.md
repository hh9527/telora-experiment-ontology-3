# 公共查询契约（PUBLIC-QUERY-CONTRACT）

本文描述 `ent-1/src/query.telora` 公共查询面的稳定公共词汇、Request 形状、
组合/grain/capability 规则、筛选与排序/Top-N 约束、失败语义与 lowering 保证。
公共查询面只暴露业务词汇与 `lower(Request) -> Query`；**不暴露**任何表名、
列名、alias、join 路径/mapping、SQL 片段或模板，也不暴露内部中间表示（含
join mapping 的计划）。下游经 JSON/codec 直接提交业务 id，无需提交类型标识、
物理表达式或 QueryBuilder 节点。

## 词汇（业务能力）

指标（measure）与维度（dimension）都以**业务 id enum** 表达，直接从同一份
企业知识导出；本查询面不复制任何领域事实。

| 类别 | 业务 id | 粒度 | 业务定义 | 可筛选 |
| --- | --- | --- | --- | --- |
| 指标 | `OrdersCreated` | 订单级 | 创建的订单数量 | — |
| 指标 | `DeliveredPackages` | 包裹级 | 已交付的包裹数量 | — |
| 指标 | `UnitsShipped` | 货品行级 | 已发运的货物件数（货品行数量） | — |
| 维度 | `OrderMonth` | — | 订单创建的日历月份（如 `2026-08`） | 是（String） |
| 维度 | `CustomerTier` | — | 下单客户的等级（客户分层） | 是（String） |
| 维度 | `OriginRegion` | — | **订单发货仓库所在的区域**（发货地所在区域） | 是（String） |
| 维度 | `CarrierName` | — | 订单所选承运商的名称 | 否 |
| 维度 | `ServiceName` | — | 订单所选服务等级的名称 | 否 |
| 维度 | `ProductCategory` | — | 货品行所对应商品的类别 | 是（String） |
| 词汇（无能力） | `DeliveryException` | — | 封闭维度词汇；任何请求引用都失败 | 否 |

公共类型：`MeasureId`、`DimensionId`、`FilterableDimensionId`（仅
`OrderMonth`/`CustomerTier`/`OriginRegion`/`ProductCategory`）。

### 维度与指标的组合（grain / capability 规则）

| 维度 | 可组合的指标粒度 |
| --- | --- |
| `OrderMonth` / `CustomerTier` / `OriginRegion` / `CarrierName` / `ServiceName` | 订单级、包裹级、货品行级 |
| `ProductCategory` | 仅货品行级（订单级与包裹级只能经发散关系到达，因此拒绝） |

## Request 形状

```text
Subject         = { tenant: String, role: String }
MeasureRequest  = { id: MeasureId, subject: Subject, input: Value }
DimensionRequest = { id: DimensionId, subject: Subject, input: Value }
FilterRequest   = { id: FilterableDimensionId, subject: Subject, op: FilterOp, input: Value }
OrderTarget     = 'Measure(MeasureId) | 'Dimension(DimensionId)
OrderRequest    = { target: OrderTarget, direction: 'Asc | 'Desc }
QueryRequest    = {
  measures:   Array(MeasureRequest),
  dimensions: Array(DimensionRequest),
  filters:    Array(FilterRequest),
  ordering:   Array(OrderRequest),
  limit:      Option(Int),
}
```

- `FilterOp` 取 `'Eq/'Ne/'Gt/'Ge/'Lt/'Le`；本领域获准标准为 `'Eq/'Ge/'Le`，
  输入必须是字符串（`Value` 的 `'String`）。
- `ordering` 的目标必须是本次请求**已请求**的指标或维度；**`ordering` 数组顺序
  即排序优先级**：第一个条目是主排序键，第二个条目是第一个打破并列的键，
  依此类推。排序不引入新的 join。
- `limit` 必须是正整数（Top N）。
- 请求项顺序保留；顺序是确定性输出的一部分。
- 请求可由下游直接构造为 JSON/codec 值（见
  `QUERY-DESIGNER-TUTORIAL.md` 的 JSON 示例），不提交类型标识/表达式/查询节点。

### Request 输入值（`Value` 编码）JSON 形状

本 facade 的 Request 输入接受下列 `Value` JSON variant：

| JSON | variant | 用于 |
| --- | --- | --- |
| `"None"` | `'None`（单元） | 指标/维度的 `input` |
| `{"String": "..."}` | `'String(String)` | 筛选值（四个 StringKind 可筛选维度） |

`Value` 编码还存在其他标量 variant（`'Int`/`'Float`/`'True`/`'False`）与复合
variant（`'Array`/`'Object`/`'Bytes`/日期时间），但本领域的筛选声明全部是
`'StringKind` 且筛选值必须为标量，因此这些形式会在 lowering 时被拒绝（种类
不匹配或非标量）。

### Query bindings（`Val` 编码）JSON 形状

`Query.bindings` 是 `Val` 的数组，JSON 形状：

| JSON | variant |
| --- | --- |
| `{"Int": n}` | `'Int(Int)` |
| `{"String": "..."}` | `'String(String)` |
| `{"Float": f}` | `'Float(Float)` |
| `{"Bool": b}` | `'Bool(Bool)` |

本领域查询实际产生的绑定为 `'Int`（substr 字面量、limit）与 `'String`（筛选值）。
`Val` 没有 `"None"` 单元形式。

注意：Request 输入 `"None"` 与 `{"String":"..."}` 是同一个 nominal `Value`
编码的不同 variant；Query `bindings` 使用另一个 nominal `Val` 编码。二者是
不同的具名类型，只是 `'String` variant 的 JSON 形状相同。

## 组合 / grain / capability 规则

1. 一次请求必须包含**至少一个指标**。
2. 所有指标必须位于**同一粒度**（订单级 / 包裹级 / 货品行级）；跨粒度组合失败。
3. 维度必须能从指标粒度**安全到达**（见上方组合表）；只经发散关系可达的维度
   （如从订单级指标请求 `ProductCategory`）被拒绝。
4. 只有声明筛选能力的维度（`FilterableDimensionId`）可进入 `filters`；
   `CarrierName`/`ServiceName` 筛选失败。
5. `ordering` 目标必须来自本次请求已请求的指标/维度；排序不引入新的 join。
6. `limit` 必须是正整数（`'None` 表示无限制）。
7. `DeliveryException` 属于封闭维度词汇但**没有能力**，任何请求引用它都以未知
   能力失败。
8. 未知/未获准能力、未授权、粒度冲突、维度不可达或只经发散关系可达、筛选/排序
   /limit 不合法——任一情况都整体失败。

## 重复项行为

同一个指标或同一个维度在一个请求中出现多次时，当前实现的行为是**逐项保留**
（确定性）：

- 重复的指标项各自产生一个统计列；
- 重复的维度项各自产生一个分组项；
- 不静默去重，也不报错；
- 同一请求重复执行得到逐字节相同的结果。

该行为已由 `tests/query-surface.telora` 的契约检查固定（重复项确定性 + 未被
去重的可观察差异）。

## 失败语义

- lowering 失败通过 `fail!` 原子传播：**不发布部分中间结果、不产生 SQL、
  不返回部分 Query**。
- 公共 API 不返回 Rejection / 诊断数组 / 逐请求 Evidence。
- 失败由 Host 诊断呈现（非零退出 + stderr JSONL 诊断；`run --best-effort`
  会扩大诊断覆盖）。
- 查询设计者可依据公共词汇与组合规则预判的失败：未知/未获准能力、未授权、
  粒度冲突、维度不可达、只经发散关系可达、对无筛选能力维度筛选、排序目标未
  请求、limit 非正整数。
- 实现层面还强制执行能力范围校验：输出 Query 只会使用公共契约允许的算子与
  函数；任何越界都整体失败（属于实现保证，不需查询设计者处理）。

## lowering 保证

1. **确定性**：同一 `Request` 重复 `lower` 得到逐字节相同的 `Query`
   （`sql` 与 `bindings` 均一致）。
2. **参数化**：所有动态值（筛选值、字面量、limit）都进入 `bindings`；`sql`
   中只有 `?` 占位符。
3. **JSON/codec 可用**：Request 与 Query 都可经 codec 编码/JSON 解码往返；
   下游不提交类型标识、物理表达式或 QueryBuilder 节点。
4. **单一事实来源**：`lower` 只消费企业知识的 prepared ontology root 并委托
   公共查询生成器得到 `Query`；查询面不定义替代计划、不手工组装计划、不使用
   预渲染 SQL、不维护平行事实目录。
5. **revision**：规范版本标识固定为 `logistics-ontology-v1`。
6. **类型边界**：公共 API 不使用 `Any`/`Dyn` 擦除类型；`Query`、`Val`、
   业务 id enum 均为公共具名类型。

## 非泄漏声明

公共查询面的源码、导出与文档不包含：表名、列名、alias、join 路径/mapping、
SQL 片段或模板。`Query.sql` 是 lowering 的**输出**（由公共查询生成器从企业
知识生成），不是查询面内置的物理知识。
