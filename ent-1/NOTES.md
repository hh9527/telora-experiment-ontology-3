# 建模说明与验证结果（NOTES）

## 模型选择

### 实体与物理 mapping

10 个 nominal entity struct 全部声明在 `ent-1/src/model.telora`，用 typed
property 就近表达结构化物理 mapping（源表、key、FK 列），不产生预渲染 SQL：

| 实体 | 源表 | 别名 | 安全关系（child->parent FK） |
| --- | --- | --- | --- |
| Customer | customers | c | — |
| Region | regions | r | — |
| Warehouse | warehouses | w | Warehouse.region_id -> Region |
| Carrier | carriers | ca | — |
| ServiceLevel | service_levels | sl | — |
| Order | orders | o | Order.customer_id -> Customer；Order.warehouse_id -> Warehouse；Order.carrier_id -> Carrier；Order.service_level_id -> ServiceLevel |
| Package | packages | pkg | Package.order_id -> Order |
| PackageItem | package_items | pi | PackageItem.package_id -> Package；PackageItem.product_id -> Product |
| Product | products | pr | Product.category_id -> Category |
| Category | categories | cat | — |

DOMAIN 列出的 fan-out 方向（Order->Package、Package->PackageItem）由 eDSL 从
safe FK 边自动派生反向边，只进入可达性分类，不生成 join。

### 指标与维度

- `OrdersCreated`：字段级 `@ont.measure` 于 `Order.id`（`'Count`），渲染
  `count(o.id)`，精确对应物理事实 `COUNT(orders.id)`。
- `DeliveredPackages`：`Package` 类型级 `@ont.entity_measure`（COUNT(*)）。
- `UnitsShipped`：`PackageItem` 类型级 `@ont.entity_measure`（COUNT(*)）。
- `OrderMonth`：`Order.created_at` 上
  `@ont.computed_dimension_typed(..., 'Substr, [1, 7], 'StringKind)`（可筛选，
  筛选复用规范表达式）。
- `CustomerTier` / `OriginRegion` / `ProductCategory`：`@ont.dimension_typed(..., 'StringKind)`
  （可筛选）。
- `CarrierName` / `ServiceName`：`@ont.dimension`（只分组，不可筛选，符合
  DOMAIN）。
- `DeliveryException`：声明 TypeId（封闭 vocabulary 成员）但未接线，无
  capability。

### 筛选输入约定（领域输入 -> String binding）

- `OrderMonth`：`'String("2026-04")` ~ `'String("2026-06")`（范围，Ge/Le）。
- `CustomerTier`：`'String("Gold")`（等值）。
- `OriginRegion`：`'String("华东")`（等值）。
- 领域输入统一为 `'String`，由 eDSL 转换为 QB `Val` 并绑定化。

### PlanProfile

`logistics_profile`：Inner join、`Count` 聚合、`Substr/Eq/Ge/Le/And` 标量、
group by、filter、ordering、limit；distinct 与其余标量/聚合关闭。合法 Plan 通过
`qb.validate(plan, logistics_profile)`。

### authorize 策略

DOMAIN 没有 tenant/role 要求；`authorize` 接受全部受信 subject。

### 别名与顺序（字节级确定性）

固定源别名 o/c/w/r/ca/sl/pkg/pi/pr/cat；合法请求固定为：OrdersCreated 在前、
五个维度按 OrderMonth -> CustomerTier -> OriginRegion -> CarrierName ->
ServiceName 顺序、4 个筛选按 OrderMonth Ge/Le -> CustomerTier Eq ->
OriginRegion Eq 顺序、6 个排序按 count DESC -> 五维度 ASC 顺序、limit 10，
因此 join/filter/ordering 顺序固定，输出逐字节确定。

## 验证结果

| 命令 | 结果 |
| --- | --- |
| `./bin/telora run main -C ent-1` | 成功；输出 `plan=logistics-ontology-v1` + SQL + `bindings=15` |
| `./bin/telora run verify -C ent-1` | 成功；`verify ok: projections=6, joins=5, group_by=5, ordering=6, bindings=15, unprojected_joins=2` |
| `./bin/telora run invalid -C ent-1 --best-effort` | 非零退出，无 output；诊断：`dimension target only reachable via fan-out relation`（ProductCategory）与 `unknown dimension capability`（DeliveryException） |
| `./bin/telora check @test/logistics.telora -C ent-1` | `status: ok` |
| `./bin/telora query exports @bin/main.telora -C ent-1` | 成功 |

合法 SQL（`run main`，要点）：

```sql
SELECT count(o.id) AS orders_created, substr(o.created_at, ?, ?) AS order_month,
c.tier AS customer_tier, r.name AS origin_region, ca.name AS carrier_name,
sl.name AS service_name
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN warehouses AS w ON o.warehouse_id = w.id
INNER JOIN regions AS r ON w.region_id = r.id
INNER JOIN carriers AS ca ON o.carrier_id = ca.id
INNER JOIN service_levels AS sl ON o.service_level_id = sl.id
WHERE ((((substr(o.created_at, ?, ?) >= ?) AND (substr(o.created_at, ?, ?) <= ?))
  AND (c.tier = ?)) AND (r.name = ?))
GROUP BY substr(o.created_at, ?, ?), c.tier, r.name, ca.name, sl.name
ORDER BY count(o.id) DESC, substr(o.created_at, ?, ?) ASC, c.tier ASC,
r.name ASC, ca.name ASC, sl.name ASC
LIMIT ?
```

bindings = 15：substr 字面量 `1,7` ×5 处（SELECT/WHERE×2/GROUP BY/ORDER BY）
= 10，筛选值 `2026-04, 2026-06, Gold, 华东` = 4，limit `10` = 1。顺序 = SQL
中 `?` 出现顺序。

## 风险与待确认

1. **bindings=15 依赖渲染结构。** verify/tests 按 GOAL 只断言"非空 bindings"与
   确定性，不锁定精确数量；若上游改变 substr 字面量绑定化策略，NOTES 中的 15
   需同步复核。
2. **DeliveredPackages / UnitsShipped 的精确物理公式未在 DOMAIN 给出。** 当前按
   各自 grain 的 COUNT(*) 建模（可经安全路径 join 到 Order）。若未来要求特定
   WHERE，需调整。
3. **authorize 策略是占位。** 接受全部受信 subject；出现租户/角色要求时需修订。
4. **`DeliveryException` 以"未接线 TypeId"表达"无 capability"。** 若上游把
   "已声明 TypeId"本身视为 capability，该表达需要改为完全不声明（但那样非法
   请求将无法引用该 vocabulary 成员）。
5. **ordering 只允许"已请求"目标。** 若未来需要按未投影/未请求能力排序，当前
   eDSL 不支持（预期限制，已记入 EDSL-FEEDBACK）。
