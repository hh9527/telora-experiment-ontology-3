# EnterpriseKnowledge eDSL 能力审查（edsl-feedback.a3）

审查对象：`ontology` package 的 eDSL 送审版（`DSL-TUTORIAL.md` 与
`PUBLIC-CONTRACT.md`，含更新后的 `dimension_typed` / `computed_dimension_typed`、
`filters`、`ordering`（`OrderTarget`）、`limit` 能力）。依据：
`ent-1/DOMAIN.md`（含更新后的值筛选、排序与 Top N 要求）。本文件只做能力审查，
不开始最终建模；审查范围内不读取 `ontology/{GOAL,DESIGN,NOTES,src,tests}`。

## 结论

更新后的 eDSL 送审版完整覆盖物流履约领域更新后的合法验收场景：有类型维度筛选
（`Eq`/`Ge`/`Le`，String 参数化绑定，含计算维度筛选）、筛选维度不投影、
按指标降序 + 维度升序稳定打破并列、Top N（正整数绑定化）。非法场景
（`ProductCategory`、`DeliveryException`）仍会被整体拒绝且不发布部分 Plan / SQL。
没有发现必须新增能力才能通过验收的阻塞性缺口；上轮提出的"计算维度筛选"已在
本次更新中通过 `computed_dimension_typed` 解决。

## 领域需要 vs eDSL 支持

| 领域需求（更新后 DOMAIN.md） | eDSL 支持 | 说明 |
| --- | --- | --- |
| `OrderMonth` 筛选（范围 Ge/Le） | `@ont.computed_dimension_typed(OrderMonth, "order_month", 'Substr, [1, 7], 'StringKind)` | 筛选复用规范表达式 `substr(created_at, ?, ?) >= ?`，不退回原始列、不复制 capability；内部字面量与筛选值都进 bindings。 |
| `CustomerTier` / `OriginRegion` / `ProductCategory` 筛选（Eq） | `@ont.dimension_typed(Cap, alias, 'StringKind)` | `FilterOp` 含 `'Eq/'Ge/'Le`（另有 `'Ne/'Gt/'Lt`）；输入 `Value` 由企业知识经 `value_to_val` 转 QB `Val` 绑定化。 |
| `CarrierName` / `ServiceName` 无筛选能力 | 普通 `@ont.dimension`（kind = None） | 契约明确：未声明筛选能力的维度进入 filters 以 `dimension has no filter capability` 原子失败。 |
| 筛选维度可以不出现在分组结果中 | filters 独立于 measures/dimensions；筛选维度实体路径并入 join（共享边去重） | "未投影筛选路径"由 eDSL 处理。 |
| 多条件筛选（2026-04 ~ 2026-06 等） | 同一维度可多个 filter；全部条件按请求顺序 `And` 合并为全局 WHERE | 值进入 bindings，顺序 = SQL 中 `?` 出现顺序。 |
| 排序：指标降序 + 维度升序稳定 tie-break | `ordering: [{target: OrderTarget, direction}]`，`OrderTarget = 'Measure(Type) / 'Dimension(Type)` 显式区分类别 | 目标必须是本次请求已请求的 measure/dimension（按类别解析）；eDSL 只从规范表达式构造 `OrderItem`。 |
| Top N：正整数 | `limit: Option(Int)` | `'Some(0)`/负数原子失败；成功写入 `Plan.limit` 并绑定化（`LIMIT ?`）。 |
| 合法场景五 join + group by + 投影 | safe 路径 BFS、Inner join、group_by = 全部维度表达式 | 无变化。 |
| 非法维度整体失败 | 未知能力 / 不可达 / 只经 fan-out 可达 / 未授权均 `fail!`，不发布部分 Plan | 契约明确"维度目标（含筛选维度）只经 fan-out 可达时拒绝发布"。 |
| 确定性 + 动态数据全在 bindings | 契约保证 3/5 | 筛选值、substr 字面量、limit 全部绑定化。 |
| revision 固定 `logistics-ontology-v1` | `prepare_root(revision, ...)`，`plan.revision` 原样保留 | 无变化。 |

## 摩擦与澄清点（不阻塞验收）

1. **`entity_measure` 只表达 COUNT(*)；`OrdersCreated` 需字段级 measure。**
   `COUNT(orders.id)` 用 `@ont.measure(OrdersCreated, "orders_created", 'Count)`
   挂在 `Order.id` 上，渲染 `count(o.id)`。
2. **筛选输入种类由领域自定。** 本领域四个可筛选维度都是 `'StringKind`
   （月份范围、客户等级、区域名、商品类别名）；`OrderMonth` 用
   `computed_dimension_typed`。筛选值语义（如月份 `'2026-04'`、等级
   `'Gold'`、区域 `'华东'`）是领域输入约定，记入 NOTES。
3. **ordering 目标是"已请求"能力。** 合法场景的 tie-break 需要按
   `OrdersCreated`（measure）与五个已请求维度排序；eDSL 用 `OrderTarget`
   标签区分并只允许已请求目标，与 DOMAIN 场景一致。按未投影/未请求能力排序
   当前不支持（属预期限制）。
4. **authorize 语义仍由领域自定。** 同前版，无变化。

## 对最终建模的边界提示

- 请求顺序决定 filter/join/投影/排序顺序，是字节级确定性的组成部分；
  `main.telora` 必须固定：measure、dimensions、filters、ordering、limit。
- 渲染别名必须为合法 SQL 标识符；本领域别名均合法。
- `DeliveryException` 不声明任何能力；引用它以未知能力失败。
- 更新后的合法场景：4 个 filter 项（OrderMonth Ge/Le、CustomerTier Eq、
  OriginRegion Eq）、5 个维度、5 个 join、6 个投影、6 个排序项（count DESC +
  5 维度 ASC）、limit 10。bindings 非空且顺序稳定（verify 断言"非空 bindings"
  与确定性，不锁定精确数量以免过度耦合渲染细节）。

## 对上游的具体建议（非阻塞）

- 教程已示例 `filters`/`ordering`/`limit` 与 `OrderTarget`；建议再补一句
  "筛选维度可以是计算维度（如按月截取）" 的说明（契约已明确
  `computed_dimension_typed` 的语义，教程示例未覆盖）。
- 文档可明确 `entity_measure`（COUNT(*)）与字段级 `measure`（COUNT(column)）
  在 `'Count` 下的渲染差异（沿用前轮建议）。
