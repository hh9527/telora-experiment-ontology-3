# 上游使用摩擦（UPSTREAM-FEEDBACK）

依据 `ent-1/DOMAIN.md`（含更新后的值筛选、排序与 Top N 要求）完成
`logistics-ontology-v1` 建模时的具体使用摩擦，按 QueryBuilder / eDSL 分区记录。
均为使用层面意见，不涉及上游私有实现细节。

## QueryBuilder（query-builder 公共交付）

1. **筛选 / 排序 / Top N 无摩擦。** `Eq`/`Ge`/`Le`/`And` 标量与 String 字面量
   绑定化、`ORDER BY count(...) DESC, substr(...) ASC`（聚合在 ORDER BY 中）、
   `LIMIT ?` 绑定化均按文档工作，bindings 顺序 = SQL 中 `?` 出现顺序（本轮
   合法场景 15 个绑定：substr 字面量 ×10 + 筛选值 ×4 + limit ×1）。
2. **教程未示例"ORDER BY 表达式可以是聚合调用"。** 实测 `OrderItem.expr` 为
   `'AggCall` 合法（`ORDER BY count(o.id) DESC`）；建议文档补充一句。
3. **profile 派生仍需直接构造 struct。** 需要同时开启 filter/order/limit 并只留
   `Substr/Eq/Ge/Le/And` 标量时，`with_*` helper 不够，直接构造 `PlanProfile`
   字面量最清晰（struct 公开，可行，仅提示）。

## EnterpriseKnowledge eDSL（ontology 公共交付）

1. **`computed_dimension_typed` 满足 OrderMonth 筛选。** 筛选复用规范表达式
   `substr(created_at, ?, ?) >= ?`，内部字面量与筛选值都进入 bindings，不退回
   原始列；与 DOMAIN 的 `OrderMonth = substr(orders.created_at, 1, 7)` 一致。
2. **`dimension_typed('StringKind)` 满足 CustomerTier / OriginRegion /
   ProductCategory 筛选。** 未声明筛选能力的维度（`CarrierName`/`ServiceName`
   普通 `dimension`）进入 filters 会以 `dimension has no filter capability`
   原子失败，符合 DOMAIN"这两个维度没有筛选能力"。
3. **未投影筛选路径工作良好。** 仅按 `CustomerTier` 筛选、不投影该维度的请求
   会把 customers join 并入（未投影筛选路径验证通过：1 个分组 + 2 个 join）。
4. **`OrderTarget` 标签（'Measure/'Dimension）清晰无歧义。** 排序目标必须是已
   请求能力；合法场景的"指标降序 + 维度升序"tie-break 按请求顺序构造。
5. **`QueryRequest` 现在有 5 个字段**（measures/dimensions/filters/ordering/
   limit）；构造请求与非法请求都要显式给出空数组/`'None`，容易遗漏。
6. **binary 入口只能 export `output`。** 默认 Entry 的 `MainType` 期望 Main
   export record 恰为 `{output: String}`；额外 export（即使类型合法）会使 record
   不可赋值。验证/非法根应拆到独立 binary（`verify`、`invalid`），`invalid`
   的失败根全部位于该 binary 内。
7. **authorize 契约无领域语义。** 同前版：`Subject = {tenant, role}` 在 DOMAIN
   无对应要求；模型采用接受全部受信 subject 的平凡策略。
