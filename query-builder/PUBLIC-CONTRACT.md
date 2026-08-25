# QueryBuilder 公共契约

本文档描述 QueryBuilder 的稳定公共边界。外部依赖者导入
`query-builder/lib.telora`（manifest 依赖名），不导入 package 私有的 `@src` 路径。
内部模块布局、实现算法与辅助函数不是本契约的一部分。

## 1. 目标与边界

- 领域无关：不包含 ontology、企业实体、指标、维度或查询题面概念。
- 方言：本轮只实现 SQLite 的 `Plan -> Query` 具体化，不扩展其他 SQL 后端。
- 公共 API 不使用 `Any`、`Dyn`、native 声明，也不以 String 充当所有语义身份。
- 运行时值只能作为有类型绑定值（`Val`）进入 bindings；SQL 标识符与用户值在
  类型与 lowering 路径上分离。

## 2. 公共类型

```telora
type Val = enum {
    'String(String), 'Int(Int), 'Float(Float), 'Bool(Bool),
};

type Query = struct {
    sql: String,
    bindings: Array(Val),
};

type ColumnRef = struct { alias: String, column: String };
type TableSource = struct { name: String, alias: String };
type JoinKind = enum { 'Inner, 'Left };
type EquiCondition = struct { left: ColumnRef, right: ColumnRef };
type Join = struct { kind: JoinKind, table: TableSource, on: Array(EquiCondition) };

type ScalarFunc = enum { 'Substr, 'Length, 'Upper, 'Lower, 'Abs };
type ScalarCall = struct { func: ScalarFunc, args: Array(ValueExpr) };
type ValueExpr = enum {
    'Column(ColumnRef),
    'Value(Val),
    'Scalar(ScalarCall),
};

type CompareOp = enum { 'Eq, 'Ne, 'Lt, 'Le, 'Gt, 'Ge };
type Comparison = struct { op: CompareOp, left: ValueExpr, right: ValueExpr };
type BoolExpr = enum {
    'Compare(Comparison),
    'And(Array(BoolExpr)),
    'Or(Array(BoolExpr)),
    'Not(BoolExpr),
};

type AggregateFunc = enum { 'Count, 'Sum, 'Avg, 'Min, 'Max };
type AggCall = struct { func: AggregateFunc, arg: ValueExpr, distinct: Bool };
type SelectExpr = enum { 'Value(ValueExpr), 'Agg(AggCall) };
type ProjectItem = struct { expr: SelectExpr, alias: String };
type OrderDir = enum { 'Asc, 'Desc };
# 排序表达式覆盖 SelectExpr：可排序值表达式（列/绑定值/标量）或聚合结果。
type OrderItem = struct { expr: SelectExpr, dir: OrderDir };

type Plan = struct {
    revision: String,
    source: TableSource,
    joins: Array(Join),
    projection: Array(ProjectItem),
    filter: Option(BoolExpr),
    group_by: Array(ValueExpr),
    order_by: Array(OrderItem),
    limit: Option(Int),
};

type PlanProfile = struct {
    allow_filter: Bool,
    allow_join: Bool,
    join_kinds: Array(JoinKind),
    allow_aggregation: Bool,
    aggregate_functions: Array(AggregateFunc),
    allow_distinct: Bool,
    allow_group_by: Bool,
    allow_order_by: Bool,
    allow_limit: Bool,
    scalar_functions: Array(ScalarFunc),
};

type OperatorUse = struct {
    uses_filter: Bool,
    uses_join: Bool,
    join_kinds: Array(JoinKind),
    uses_aggregation: Bool,
    aggregate_functions: Array(AggregateFunc),
    uses_distinct: Bool,
    uses_group_by: Bool,
    uses_order_by: Bool,
    uses_limit: Bool,
    scalar_functions: Array(ScalarFunc),
};
```

### 标准算子 vocabulary

封闭、可枚举，覆盖：数据源（`TableSource`）、列与绑定值表达式
（`ValueExpr`）、标量调用（`ScalarFunc`）、聚合（`AggregateFunc`）、投影
（`ProjectItem`）、过滤（`BoolExpr`）、等值连接（`Join`/`EquiCondition`）、
分组（`group_by`）、排序（`OrderItem`，表达式覆盖 `SelectExpr`，可排序聚合结果）
和 limit。

同名算子语义不随 profile 或调用方变化。`PlanProfile.allow_distinct` 只约束
聚合调用的 `distinct` 标志；为 `'False` 时验证必须拒绝 distinct aggregate
（无论出现在投影还是排序表达式中）。本版本不引入顶层 `SELECT DISTINCT` 算子。

### 细化数组语义

`join_kinds`、`aggregate_functions`、`scalar_functions` 是白名单细化数组：
为空时表示该类能力均不允许。例如 `scalar_functions: []` 表示不接受任何标量调用。

### 标量 arity 契约

- `Substr`：严格接受 2 或 3 个参数，表达 `substr(value, start)` 与
  `substr(value, start, length)`；
- `Length` / `Upper` / `Lower` / `Abs`：严格接受 1 个参数。

### 标识符契约

表名、别名、列名必须匹配 `^[A-Za-z_][A-Za-z0-9_]*$`。违反者以
`structure: invalid SQL identifier` 失败。

### limit 契约

`limit: Option(Int)` 必须是正整数。`validate` 与 `transform_sqlite` 拒绝
`limit <= 0`（`structure: limit must be a positive integer`），避免 SQLite
`LIMIT -1` 退化为无限制；`'None` 表示不限制。

### filter 与 join 契约

- 单个筛选直接使用具体 `BoolExpr`；`'And(...)` / `'Or(...)` 至少两个元素
  （`structure: AND/OR requires at least two operands`）。
- `joins` 数组顺序就是规范的关系选择与渲染顺序；`on` 为有序等值条件，按
  `AND` 连接。
- `order_by` 表达式边界为 `SelectExpr`；QueryBuilder 不强制“只能排序已选投影”，
  需要该约束的 eDSL 在构造 Plan 时自行把关。

## 3. 公共能力

```telora
full_profile: Fn() -> PlanProfile
operators: Fn(Plan) -> OperatorUse
profile_accepts: Fn(PlanProfile, OperatorUse) -> Bool
plan_within_profile: Fn(PlanProfile, Plan) -> Bool
validate: Fn(PlanProfile, Plan) -> Plan
transform_sqlite: Fn(Plan) -> Query
build_query: Fn(PlanProfile, Plan) -> Query
```

- `operators(plan)` 是纯摘要：Plan 实际使用的算子与细化能力。聚合、distinct
  与 scalar 能力同时覆盖投影与排序表达式（`order_by` 可排序聚合结果）。
- `profile_accepts` / `plan_within_profile` 是纯 Bool 谓词，判断
  `operators(plan) <= profile`。
- `validate(profile, plan)` 是纯验证：发现 profile 越界、非法结构、无效标识符
  或未绑定值时 `fail!`；成功时返回原 Plan。不发布部分结果。
- `transform_sqlite(plan)` 是纯且确定的 SQLite 具体化：先做结构校验，再按
  规范顺序生成 SQL 与有序 bindings。非法或无法具体化的 Plan 以 `fail!` 失败。
- `build_query(profile, plan)` 等价于 `transform_sqlite(validate(profile, plan))`。

## 4. 确定性保证

同一个合法 Plan：

- 逐字节产生相同 `Query.sql`；
- 产生相同顺序的 `Query.bindings`；
- 保留投影、join、grouping、ordering 的规范顺序：
  `SELECT / FROM / JOIN / WHERE / GROUP BY / ORDER BY / LIMIT`；
- 每个 `?` 占位符对应一个绑定值，顺序与 SQL 文本一致；
- 所有动态值都进入 bindings，SQL 文本不承担字符串 escape。

## 5. 失败契约

失败通过 `fail!` 产生，消息前缀区分类别：

| 前缀 | 类别 | 触发函数 |
| --- | --- | --- |
| `profile: ...` | profile 越界 | `validate`、`build_query` |
| `structure: ...` | Plan 非法结构 / 无效标识符 / 未知别名 / arity 等 | `validate`、`transform_sqlite` |
| `transform: ...` | Query 转换无法具体化（本版本防御性路径） | `transform_sqlite` |

非法、profile 不支持或 SQLite 无法具体化的 Plan 不会产生部分 Query。

## 6. 验证命令

```text
./bin/telora run main -C query-builder
./bin/telora run verify -C query-builder
./bin/telora run invalid -C query-builder --best-effort
./bin/telora check @test/query-builder.telora -C query-builder
./bin/telora query exports @bin/main.telora -C query-builder
```

## 7. 版本说明

- 当前实现：SQLite 后端；`Val` 支持 String/Int/Float/Bool，不含 Bytes。
- 不做多后端插件协议抽象；不接收预渲染的 SELECT/JOIN/GROUP BY 片段作为表达式。
