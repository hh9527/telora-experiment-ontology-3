# QueryBuilder 教程（A2/A3 可独立使用）

QueryBuilder 是一个领域无关的基础 Telora package：它定义封闭、可枚举的标准
查询计划算子 vocabulary，提供 `PlanProfile` 能力声明、纯验证和确定性的
SQLite `Plan -> Query` 具体化。它不了解 ontology、企业实体、指标、维度或查询题面。

阅读本文后，你应该能够：

1. 声明你的代码接受的 `PlanProfile`；
2. 使用标准算子构造 `Plan`；
3. 验证 `operators(plan) <= profile`；
4. 把 Plan 确定性具体化为 SQLite `Query`；
5. 判断失败来自 profile 越界、Plan 结构还是 Query 转换。

## 0. 导入边界

QueryBuilder 的公共入口是 `src/lib.telora`。外部依赖者通过 manifest 中的依赖名
导入它，**不要**使用 package 私有的 `@src` 路径：

```telora
# 外部 crate（已在 telora-deps.json 声明 query-builder 依赖）
import "query-builder/lib.telora" as qb;
```

本 package 内部使用 `@src/lib.telora`（二进制入口与测试同理）：

```telora
# query-builder 内部的 src/bin、tests
import "@src/lib.telora" as qb;
```

## 1. 声明 PlanProfile

`PlanProfile` 是标准算子能力的显式子集。基础算子（数据源、列、绑定值、投影）
始终可用；profile 只约束更高级的能力，并可以细化 join kind、aggregate function
和 scalar function。

```telora
let profile: qb.PlanProfile = {
    allow_filter: 'True,
    allow_join: 'True,
    join_kinds: ['Inner, 'Left],          # 允许的 join kind
    allow_aggregation: 'True,
    aggregate_functions: ['Count, 'Sum],  # 允许的 aggregate function
    allow_distinct: 'True,                # 允许 distinct aggregate
    allow_group_by: 'True,
    allow_order_by: 'True,
    allow_limit: 'True,
    scalar_functions: ['Substr],          # 允许的 scalar function
};
```

`qb.full_profile()` 返回接受全部标准算子与全部细化能力的 profile。

细化数组为空时表示该类能力均不允许：例如 `join_kinds: []` 表示不接受任何
join（即使 `allow_join: 'True`），`aggregate_functions: []` 表示不接受任何聚合，
`scalar_functions: []` 表示不接受任何标量调用。

`PlanProfile.allow_distinct` 只约束聚合调用的 `distinct` 标志；为 `'False` 时，
任何 `count(distinct ...)` 之类的 distinct aggregate 都会被验证拒绝。本轮没有
顶层 `SELECT DISTINCT` 算子。

profile 是能力声明，不是隐式全局状态：它不改变算子语义。同一个 Plan 在
不同（都接受它的）profile 下产生完全相同的 Query。

## 2. 构造 Plan

Plan 至少完整保留：不透明的 String `revision`、基础数据源、有序投影、filter、
按顺序选择的 join 及其结构化等值条件、grouping、ordering 和 limit。

```telora
def build_plan: Fn() -> qb.Plan = fn() {
    {
        revision: "demo-orders-1",
        source: {name: "orders", alias: "o"},
        joins: [{
            kind: 'Left,
            table: {name: "customers", alias: "c"},
            on: [
                {left: {alias: "o", column: "customer_id"}, right: {alias: "c", column: "id"}},
            ],
        }],
        projection: [
            {expr: 'Value('Column({alias: "o", column: "id"})), alias: "order_id"},
            {expr: 'Value('Scalar({func: 'Substr,
                args: ['Column({alias: "c", column: "name"}),
                       'Value('Int(1)),
                       'Value('Int(3))]})), alias: "name_prefix"},
            {expr: 'Agg({func: 'Count, arg: 'Column({alias: "o", column: "id"}),
                distinct: 'True}), alias: "order_count"},
        ],
        filter: 'Some('Compare({op: 'Gt,
            left: 'Column({alias: "o", column: "total"}),
            right: 'Value('Int(100))})),
        group_by: ['Column({alias: "o", column: "customer_id"})],
        order_by: [
            {expr: 'Agg({func: 'Count, arg: 'Column({alias: "o", column: "id"}),
                distinct: 'True}), dir: 'Desc},
            {expr: 'Value('Column({alias: "c", column: "name"})), dir: 'Asc},
        ],
        limit: 'Some(25),
    }
};
```

### 排序可以引用聚合结果（Top N）

`OrderItem.expr` 的类型是 `SelectExpr`，因此 `ORDER BY` 既可以排序普通值表达式，
也可以结构化排序聚合结果：

```text
ORDER BY COUNT(orders.id) DESC, <dimensions> ASC
```

对应写法（聚合降序 + 维度升序）：

```telora
order_by: [
    {expr: 'Agg({func: 'Count, arg: 'Column({alias: "o", column: "id"}), distinct: 'True}), dir: 'Desc},
    {expr: 'Value('Column({alias: "c", column: "name"})), dir: 'Asc},
],
```

排序表达式中的聚合、distinct 与 scalar 能力会被 `operators(plan)` 识别，并受
profile 约束（例如 `allow_distinct: 'False` 或 `aggregate_functions` 不含
`'Count` 时，上述 Plan 会被验证拒绝）。

### limit 是正整数（Top N 语义）

`limit: Option(Int)` 必须是正整数。`validate` 与 `transform_sqlite` 都会拒绝
`limit <= 0`（`structure: limit must be a positive integer`），避免 SQLite
`LIMIT -1` 退化为无限制。省略 limit（`'None`）表示不限制。

### filter 与布尔表达式

单个筛选直接写具体 `BoolExpr`，不要构造少于两个元素的 `And`/`Or`：

```telora
filter: 'Some('Compare({op: 'Gt,
    left: 'Column({alias: "o", column: "total"}),
    right: 'Value('Int(100))})),
```

`'And(...)` / `'Or(...)` 的数组必须至少有两个元素（结构校验）。

### joins 数组顺序

`joins` 数组的顺序就是规范的关系选择与渲染顺序：每个 join 依次以
`INNER JOIN`/`LEFT JOIN ... ON <equi-conditions>` 渲染，等值条件按 `on` 数组
顺序以 `AND` 连接。

### 算子 vocabulary 速查

| 概念 | 类型 | 说明 |
| --- | --- | --- |
| 数据源 | `TableSource {name, alias}` | 基础表，`name`/`alias` 必须是合法 SQL 标识符 |
| 列引用 | `ColumnRef {alias, column}` | 必须引用已知别名 |
| 绑定值 | `Val = 'String / 'Int / 'Float / 'Bool` | 所有动态值，进入 bindings |
| 标量调用 | `ScalarCall {func, args}` | `Substr` 严格 2 或 3 参；`Length/Upper/Lower/Abs` 1 参 |
| 聚合 | `AggCall {func, arg, distinct}` | `Count/Sum/Avg/Min/Max`，各 1 个参数 |
| 投影 | `ProjectItem {expr, alias}` | `SelectExpr = 'Value / 'Agg` |
| filter | `BoolExpr` | `'Compare(Comparison)`、`'And`、`'Or`（≥2 项）、`'Not` |
| 等值连接 | `Join {kind, table, on}` | `'Inner` / `'Left`；`on` 为有序等值条件 |
| 分组 | `group_by: Array(ValueExpr)` | 有序 |
| 排序 | `OrderItem {expr: SelectExpr, dir}` | `'Asc` / `'Desc`，有序；可排序值表达式或聚合结果 |
| limit | `limit: Option(Int)` | 正整数 |

标识符（表名、别名、列名）与用户值在类型上分离：标识符是 String 字段并经过
校验；用户值只能是 `Val`，永远不会拼进 SQL 文本。

## 3. 验证 operators(plan) <= profile

```telora
let use = qb.operators(plan);
# use: OperatorUse —— Plan 实际使用的算子摘要（join kinds、聚合函数、标量函数等）

let accepted: Bool = qb.plan_within_profile(profile, plan);
# 或分两步：
let use = qb.operators(plan);
let accepted: Bool = qb.profile_accepts(profile, use);
```

需要正式提交前检查时使用 `qb.validate(profile, plan)`：它返回原 Plan，
任何越界/结构问题都以 `fail!` 失败。

```telora
let checked = qb.validate(profile, plan);   # 失败时不会返回
let query = qb.transform_sqlite(checked);
```

## 4. 确定性具体化为 SQLite Query

```telora
def transform_sqlite: Fn(qb.Plan) -> qb.Query
def build_query: Fn(qb.PlanProfile, qb.Plan) -> qb.Query   # validate + transform

type Query = struct {
    sql: String,
    bindings: Array(Val),
};
```

`transform_sqlite` 是纯且确定的：同一个合法 Plan 逐字节产生相同 SQL 与相同顺序
的 bindings。它保留投影、join、grouping、ordering 的规范顺序：

```text
SELECT <projection> FROM <source> [JOIN ...] [WHERE ...] [GROUP BY ...] [ORDER BY ...] [LIMIT ?]
```

所有运行时值（包括 filter 中的值、limit 值、substr 参数）都按 SQL 中出现顺序进入
`bindings`；SQL 文本只使用 `?` 占位符，不做字符串 escape。

示例（对应第 2 节 Plan）：

```text
sql: SELECT "o"."id" AS "order_id", substr("c"."name", ?, ?) AS "name_prefix",
     count(distinct "o"."id") AS "order_count"
     FROM "orders" AS "o" LEFT JOIN "customers" AS "c"
     ON "o"."customer_id" = "c"."id"
     WHERE ("o"."total" > ?) GROUP BY "o"."customer_id"
     ORDER BY count(distinct "o"."id") DESC, "c"."name" ASC LIMIT ?
bindings: [1, 3, 100, 25]
```

### order_by 表达式边界

`order_by` 的表达式边界就是 `SelectExpr`：可以排序任何列、绑定值、标量调用或
聚合结果（聚合只允许出现在投影与排序中）。QueryBuilder 不强制“只能排序已选投影”；
如果 eDSL 需要该约束（例如只允许按 `ProjectItem.alias` 排序），由 eDSL 在构造
Plan 时自行把关，因为 QueryBuilder 面向的是结构化表达式，不接受预渲染 SQL 片段
或物理裸列冒充聚合结果。

## 5. 判断失败类别

失败全部通过 `fail!` 产生，消息带有类别前缀：

| 前缀 | 含义 | 触发点 |
| --- | --- | --- |
| `profile: ...` | profile 越界（算子不在 profile 接受的能力内） | `validate` / `build_query` |
| `structure: ...` | Plan 非法结构 / 无效标识符 / 未知别名 / 标量 arity 等 | `validate` / `transform_sqlite` |
| `transform: ...` | Query 转换无法具体化（本版本防御性路径） | `transform_sqlite` |

典型例子：

- `profile: distinct aggregate not allowed` —— profile 关闭 `allow_distinct`，
  Plan 使用了 `count(distinct ...)`（无论在投影还是排序中）；
- `structure: invalid SQL identifier` —— 表名/别名/列名不匹配
  `^[A-Za-z_][A-Za-z0-9_]*$`；
- `structure: column references unknown alias` —— 列引用未声明的别名；
- `structure: scalar call has invalid arity` —— `Substr` 参数不是 2 或 3 个
  （包括出现在排序表达式中的标量调用）；
- `structure: limit must be a positive integer` —— `limit <= 0`。

非法或 profile 不支持的 Plan 不会发布部分 Query：失败时没有 Query 输出。

## 6. 运行验证命令

```bash
./bin/telora run main -C query-builder          # 合法 Plan -> 参数化 Query
./bin/telora run verify -C query-builder        # profile 覆盖、顺序、确定性
./bin/telora run invalid -C query-builder --best-effort  # 非法 Plan：诊断且无 Query
./bin/telora check @test/query-builder.telora -C query-builder  # 公共契约检查
./bin/telora query exports @bin/main.telora -C query-builder    # 入口接口
```
