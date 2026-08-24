# QueryBuilder 能力审查（qb-feedback.a3）

审查对象：`query-builder` package 的公共草案（`QUERY-BUILDER-TUTORIAL.md` 与
`PUBLIC-CONTRACT.md`）。依据：`ent-1/DOMAIN.md`（含更新后的值筛选、排序与
Top N 要求）。本文件只做能力审查，不开始最终建模；审查范围内不读取
`query-builder/{GOAL,DESIGN,NOTES,src,tests}`。算子行为已用公共 API 实测验证。

## 结论

QueryBuilder 公共草案覆盖更新后物流履约领域合法场景所需的全部算子与 Plan
形状：投影、结构化等值 join、`substr` 计算维度、值筛选（`Eq`/`Ge`/`Le` +
`And` 合并、String 字面量绑定化）、聚合排序（`count(...) DESC` + 维度
`ASC` 稳定打破并列）、Top N（`LIMIT ?` 绑定化）。未发现必须新增算子或改变
Plan 形状的缺口。领域侧（最终模型）仍负责 grain/capability 校验与公共
JSON/codec 请求形状，这是预期边界。

## 领域所需的 Plan 形状（按更新后的 DOMAIN.md）

合法场景 `OrdersCreated`：筛选 2026-04 ~ 2026-06（`OrderMonth` 范围）、
Gold 客户（`CustomerTier` 等值）、华东地区（`OriginRegion` 等值），按
`OrderMonth`、`CustomerTier`、`OriginRegion`、`CarrierName`、`ServiceName`
分组，按订单数降序、维度升序稳定打破并列，取前 10：

- 基础源：`orders`；五个安全 many-to-one 关系 join（含 Warehouse→Region
  多跳链）。
- 投影与分组：`COUNT(orders.id)`、`substr(orders.created_at, 1, 7)`、
  `customers.tier`、`regions.name`、`carriers.name`、`service_levels.name`。
- filter：`OrderMonth >= '2026-04' AND OrderMonth <= '2026-06'`、
  `CustomerTier = 'Gold'`、`OriginRegion = '华东'`（值均为 String 绑定）。
- ordering：`count(orders.id) DESC` 后接五个维度表达式 `ASC`。
- limit：`10`（绑定化）。
- revision 固定为 `logistics-ontology-v1`。

非法场景（`OrdersCreated` 按 `ProductCategory` 与 `DeliveryException` 分组）
必须整体失败：不发布任何部分计划、不产生 SQL。

## 能力逐项核对（含实测验证）

| 领域需求 | QueryBuilder 支持 | 实测/说明 |
| --- | --- | --- |
| `COUNT(orders.id)` | `agg_call('Count, 'Some(col_expr(...)), 'False)` | 投影与 `ORDER BY count(o.id) DESC` 均可渲染。 |
| `substr(orders.created_at, 1, 7)` | `scalar_call('Substr, [...])` | 3 参形式；SELECT/GROUP BY/WHERE/ORDER BY 中均可出现，字面量全部绑定化。 |
| 值筛选（Eq/Ge/Le，String 绑定） | `scalar_call('Eq/'Ge/'Le, ...)` + `qb.lit('String(...))` | 实测渲染 `((substr(...) >= ?) AND (substr(...) <= ?))`；`'String` 是 `Val` 成员。 |
| 多条件合并 | `scalar_call('And, [...])` | `And` 在标量集合内，可任意嵌套。 |
| 聚合排序 + 维度稳定打破并列 | `OrderItem {expr: Expr, direction}` | `Expr` 含 `'AggCall`；实测 `ORDER BY count(o.id) DESC, substr(...) ASC` 合法。 |
| Top N | `Plan.limit: Option(Int)` | 渲染 `LIMIT ?`，limit 值进入 bindings。 |
| 五个等值 join（含多跳 Warehouse→Region） | `Array(Join)` + `EquiCondition` | 多跳链合法（join 右源可被后续 join 引用）。 |
| 结构化物理 mapping（禁预渲染 String） | `Source` + `EquiCondition {left, right}` | 与 DOMAIN 要求一致。 |
| 确定性 + 动态数据全在 bindings | `transform_sqlite` 保证 | 实测 bindings 顺序 = SQL 中 `?` 出现顺序（示例 13 个绑定）。 |
| revision 原样保留 | `Plan.revision: String` | 契约示例即 `"logistics-ontology-v1"`。 |

## 领域将声明的 PlanProfile（审查意见）

更新后的合法场景需要 filter、ordering、limit，因此领域 profile 应基于
`standard_profile` 收紧为：

- `allow_joins: 'True`，`join_kinds: ['Inner]`；
- `allow_filter: 'True`（值筛选必需）；
- `allow_group_by: 'True`；
- `allow_order_by: 'True`（聚合 DESC + 维度 ASC）；
- `allow_limit: 'True`（Top N）；
- `allow_distinct: 'False`；
- `scalar_functions: ['Substr, 'Eq, 'Ge, 'Le, 'And]`（可含 `'Ne`，按需）；
- `aggregate_functions: ['Count]`。

该 profile 由领域知识声明，供最终模型在发布 Plan 前验证，并由公共
QueryBuilder 的 `validate`/`transform_sqlite` 强制执行。

## 边界与风险（需在最终建模中落实）

1. **grain/capability 校验必须由领域侧完成**。QueryBuilder 不知道
   `ProductCategory` 从 Order grain 只经 fan-out 可达、`DeliveryException`
   没有 capability；非法请求必须在 Plan 构造前被领域模型拒绝。
   `transform_sqlite` 的失败原子性是对"不产生 SQL"的第二道保障。

2. **筛选与分组的关系**。"筛选维度可以不出现在分组结果中"：filter 表达式
   可以引用未投影/未分组的维度表达式；QB 不要求 filter 表达式出现在
   projections/group_by 中，实测合法。

3. **别名与顺序决定字节级确定性**。byte-identical SQL 依赖固定规范别名与
   声明顺序；领域模型必须固定别名（如 o/c/w/r/ca/sl）并记入 NOTES。

4. **多跳 join 顺序**。`Warehouse→Region` 要求 `regions` join 的左列引用
   指向 `warehouses` join 的右源别名；领域模型的 relation 展开必须保证
   join 顺序满足依赖。

## 对上游的具体建议（无阻塞性缺口）

- 教程的"标准算子 vocabulary"未示例 `OrderItem.expr` 为聚合表达式的情况；
  已在实测确认合法，建议文档补充一句"ORDER BY 表达式可以是聚合调用"。
- 无其他要求；现有 profile 派生 helper（`with_join_kinds`、
  `with_scalar_functions`、`with_aggregate_functions`）足够，关闭/开启
  filter/order/limit 需要直接构造 `PlanProfile` struct 字面量（struct 公开，
  可行，仅提示）。
