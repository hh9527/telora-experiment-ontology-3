# Ent-1 公共查询契约

本文档描述 `ent-1/src/query.telora` 的稳定公共边界：查询设计者可用的业务词汇、
Request 形状、筛选值规范、组合/grain/capability 规则、排序/Top-N 约束、失败
语义与 lowering 保证。

本契约只涉及业务词汇与请求/响应形状，**不包含任何物理模型信息**（无表名、
列名、别名、join 路径/mapping、SQL 片段或模板）。物理知识的唯一来源是私有
EnterpriseKnowledge；公共 facade 从同一份私有 ontology root 的已发布 property
捕获 prepared lowering，不维护第二份领域知识。

## 1. 边界

- 下游只需提交业务词汇与筛选值；不需要提交 TypeId、物理表达式或 QueryBuilder
  节点。
- 公共边界不使用 `Any` / `Dyn` 擦除类型。
- 失败是原子的：非法请求不发布部分 Plan，不产生 Query。

## 2. 业务词汇

```telora
type Measure = enum {
    'OrdersCreated,
    'DeliveredPackages,
    'UnitsShipped,
};

type Dimension = enum {
    'OrderMonth,
    'CustomerTier,
    'OriginRegion,
    'CarrierName,
    'ServiceName,
    'ProductCategory,
    'DeliveryException,
};

type FilterOp = enum { 'Eq, 'Ge, 'Le };
type OrderDirection = enum { 'Asc, 'Desc };
```

- `DeliveryException` 属于维度词汇，但**没有获准 capability**：在请求中使用它
  会被拒绝（`unauthorized dimension` 语义）。保留在词汇中是为了对未授权的
  业务意图给出稳定诊断；它不能用于分组、排序或筛选。
- `ProductCategory` 能力获准，但从订单 grain 只能经 fan-out 到达；在订单
  相关请求中使用它会被拒绝（`dimension not safely reachable` 语义）。
- `CarrierName`、`ServiceName` 与 `DeliveryException` **没有筛选能力**；把它们
  用作筛选维度会被拒绝。

## 3. 筛选能力与值规范

以下维度支持参数化值筛选（`'Eq` / `'Ge` / `'Le`，文本按字典序比较）：

| 维度 | 筛选 op | 值规范 |
| --- | --- | --- |
| `OrderMonth` | Eq / Ge / Le | 规范格式：零填充 `YYYY-MM`，如 `"2026-04"`；只有该格式使 String 字典序与月份顺序一致 |
| `CustomerTier` | Eq / Ge / Le | 业务含义：客户分层；当前可用业务值（示例）：`"Gold"`、`"Silver"`、`"Bronze"` |
| `OriginRegion` | Eq / Ge / Le | 业务含义：发货来源区域；当前可用业务值（示例）：`"East China"`（华东）、`"North"`、`"South"`、`"West"` |
| `ProductCategory` | Eq / Ge / Le | 能力获准；grain 可达性仍受限（订单相关请求被拒，见 §2） |

取值集合说明：上表列出的**示例值**（如 `"Silver"`、`"North"`）用于帮助理解，
不承诺取值集合封闭；**规范要求**是格式（`OrderMonth` 的 `YYYY-MM`）与稳定语义
（`"Gold"` 为合法意图使用的客户分层值、`"East China"` 为合法意图使用的区域值，
二者均为当前规范 vocabulary 的一部分）。查询设计者应按业务数据字典提交值，
不要猜测格式。

### 月份区间（边界包含）

要取 2026 年 4 月到 6 月（含首尾），使用两个筛选：

```text
{dimension: 'OrderMonth, op: 'Ge, value: 'String("2026-04")},
{dimension: 'OrderMonth, op: 'Le, value: 'String("2026-06")},
```

组合语义为 `2026-04 <= 月份 <= 2026-06`，两个边界月份都包含在内。

## 4. 筛选值类型（Filter.value）

`Filter.value` 使用 `qb.Val`。公共契约列出其全部公共变体及适用范围：

```telora
type Val = enum {
    'String(String),
    'Int(Int),
    'Float(Float),
    'Bool(Bool),
};
```

| 变体 | 适用范围 |
| --- | --- |
| `'String(String)` | 文本维度（本查询面当前可筛选维度全部为文本） |
| `'Int(Int)` | 数值维度（当前可筛选维度未使用） |
| `'Float(Float)` | 数值维度（当前可筛选维度未使用） |
| `'Bool(Bool)` | 标志维度（当前可筛选维度未使用） |

- 当前可筛选维度（`OrderMonth`、`CustomerTier`、`OriginRegion`、
  `ProductCategory`）均为文本，**筛选值必须使用 `'String(...)`**。
- 值类型与维度不匹配（例如对文本维度传 `'Int`）会失败
  （`invalid filter value` / `invalid filter value for range comparison`）。

筛选值一律参数化进入 bindings，绝不写入 SQL 文本。

## 5. Request 形状

```telora
type Filter = struct {
    dimension: Dimension,
    op: FilterOp,
    value: qb.Val,
};

type OrderTarget = enum {
    'Measure(Measure),
    'Dimension(Dimension),
};

type Order = struct {
    target: OrderTarget,
    direction: OrderDirection,
};

type Request = struct {
    measures: Array(Measure),
    dimensions: Array(Dimension),
    filters: Array(Filter),
    ordering: Array(Order),
    limit: Option(Int),
};
```

约定：

- `measures`：至少一个指标；所有指标的 natural grain 必须兼容（不同 grain 的
  指标不能自动组合）。
- `dimensions`：分组维度，可选；从指标 grain 经安全路径可达。
- `filters`：有序；多个筛选按请求顺序以标准 AND 组合。
- `ordering`：**只能引用本请求已经选择的投影**（`'Measure(id)` /
  `'Dimension(id)` 封闭变体）；不接受任意表达式。
- `limit`：可选正整数（Top N）；非正整数必须失败。

## 6. 公共能力

```telora
lower: Fn(Request) -> qb.Query
```

- `lower` 把业务 Request 机械翻译为私有 payload 的 prepared lowering 输入，
  再经 QueryBuilder 具体化为参数化 Query。
- 同一份私有 EnterpriseKnowledge 同时服务于私有模型与公共 facade；facade
  不复制能力、关系或物理映射。

## 7. Lowering 保证

对合法 Request：

1. 每个指标/维度/筛选独立解析并授权，校验有类型输入；
2. 校验所有指标 grain 兼容；base grain 由指标决定；
3. 推导维度所需实体并选择安全关系（覆盖投影与筛选需求）；
4. 组装标准 Plan：每个请求恰有一个对应投影、与维度一致的 grouping、有序
   filter、稳定排序、Top N；
5. 排序表达式只从已解析的投影构造；
6. 通过 QueryBuilder 的 profile 验证后才发布 Plan。

### 确定性

同一个合法 Request 每次调用 `lower` 产生**逐字节相同**的 Query：

- 相同 SQL 文本；
- 相同顺序的 bindings；
- 所有动态值（筛选值、limit、computed 常量参数）都进入 bindings。

### 编码

Request 与 Query 都是普通 Telora 类型，可用 `std/codec` 编码为
`std/value.Value`，再用 `std/json.stringify` 输出 JSON。下游可以直接用 JSON
构造请求并解码结果，无需接触物理信息。

## 8. 失败语义

失败通过 `fail!` 原子发生，不发布部分 Plan / Query。典型场景：

| 场景 | 语义 |
| --- | --- |
| 未知指标/维度 | unknown measure / unknown dimension |
| 未获准指标/维度 | unauthorized measure / unauthorized dimension |
| 非法能力输入 | invalid measure input / invalid dimension input |
| 缺失筛选能力 | missing filter capability |
| 非法筛选值 | invalid filter value / invalid filter value for range comparison |
| 未请求排序目标 | unrequested ordering target |
| 非正整数 limit | limit must be a positive integer |
| 指标 grain 冲突 | measure grain conflict |
| 维度/筛选不可达或仅 fan-out | dimension not safely reachable / filter dimension not safely reachable |

**失败示例**：以下请求把 `DeliveryException` 用于分组，它没有获准 capability，
请求失败且不产生任何部分结果（无 Plan、无 Query）：

```text
{
  measures: ['OrdersCreated],
  dimensions: ['DeliveryException],
  filters: [],
  ordering: [],
  limit: 'None,
}
```

同样地，把 `ProductCategory` 用于订单相关请求的维度会因无法安全到达而失败。

## 9. 与私有模型的边界

- 公共 facade 只导出业务词汇、Request 与 `lower`；
- 不导出任何物理实体、关系、路径、profile 原始数据或 Plan 构造细节；
- 公共文档不描述物理表/列/别名/join，也不提供针对特定隐藏意图的完整预写答案。
