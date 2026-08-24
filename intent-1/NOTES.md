# A4 NOTES：typed Request 与查询结果

## Request 选择

依据 `intent-1/INTENT.md` 的私有文字意图，只使用公共查询面
（`ent-1/QUERY-DESIGNER-TUTORIAL.md`、`ent-1/PUBLIC-QUERY-CONTRACT.md`）的词汇
与 `lower(Request) -> Query`，未接触任何物理模型。

- 合法意图（2026 年 4–6 月、Gold 客户、华东发货的已创建订单数；按订单创建月份、
  客户等级、发货仓库所属地区分组；按订单数降序，只返回前 10 组，订单数相同时
  依次按月份、客户等级、地区名称升序）：
  - measures: `[OrdersCreated]`（订单级指标，业务定义“创建的订单数量”）
  - dimensions: `[OrderMonth, CustomerTier, OriginRegion]`，与意图逐项对应：
    - `OrderMonth` = “订单创建的日历月份” = 订单创建月份；
    - `CustomerTier` = “下单客户的等级” = 客户等级；
    - `OriginRegion` = “订单发货仓库所在的区域” = 发货仓库所属地区。
  - filters（全部为 `FilterableDimensionId`，op 属于获准集合 `'Eq/'Ge/'Le`，
    `input` 为 `Value` 的 `'String`）：
    - `OrderMonth Ge "2026-04"` + `OrderMonth Le "2026-06"`（闭区间，对应
      “2026 年 4 月到 6 月期间”）；
    - `CustomerTier Eq "Gold"`（对应“Gold 客户”）；
    - `OriginRegion Eq "华东"`（对应“从‘华东’地区发货”）。
  - ordering（数组顺序即排序优先级，目标均来自已请求项）：
    `Measure(OrdersCreated) Desc` 主键，`Dimension(OrderMonth) Asc`、
    `Dimension(CustomerTier) Asc`、`Dimension(OriginRegion) Asc` 依次打破并列。
  - limit: `'Some(10)`（正整数 Top N）。
  - 三个分组维度完整保留；所有筛选保留；未替换为相近业务概念。
- 非法意图（统计已创建订单数，并按所含商品的商品类别分组）：
  - measures: `[OrdersCreated]`
  - dimensions: `[ProductCategory]`
  - filters/ordering/limit 为空/`'None`。
  - 忠实保留 `OrdersCreated + ProductCategory` 组合：不删除商品类别、不改变指标
    grain、不替换为其他维度；公共模型应判定该组合不安全并整体拒绝。
- `subject` 固定为 `{tenant: "a4", role: "query-designer"}`；指标/维度 `input`
  为 `'None`。请求项顺序保留。
- Telora 代码中，业务 id 以枚举 variant atom 书写（如 `'OrdersCreated`、
  `'OrderMonth`），在 `measures`/`dimensions`/`filters`/`ordering` 的期望类型
  （`MeasureId`/`DimensionId`/`FilterableDimensionId`/`OrderTarget`）上下文内解析；
  业务文档与 JSON 示例写作 `"OrdersCreated"` 等名称，二者等价。

## 真实命令输出

### `./bin/telora run main -C intent-1`（合法意图，成功）

stdout（完整 `{sql, bindings}`，同时保留两者）：

```json
{"bindings":[{"Int":1},{"Int":7},{"Int":1},{"Int":7},{"String":"2026-04"},{"Int":1},{"Int":7},{"String":"2026-06"},{"String":"Gold"},{"String":"华东"},{"Int":1},{"Int":7},{"Int":1},{"Int":7},{"Int":10}],"sql":"SELECT count(o.id) AS orders_created, substr(o.created_at, ?, ?) AS order_month, c.tier AS customer_tier, r.name AS origin_region FROM orders AS o INNER JOIN customers AS c ON o.customer_id = c.id INNER JOIN warehouses AS w ON o.warehouse_id = w.id INNER JOIN regions AS r ON w.region_id = r.id WHERE ((((substr(o.created_at, ?, ?) >= ?) AND (substr(o.created_at, ?, ?) <= ?)) AND (c.tier = ?)) AND (r.name = ?)) GROUP BY substr(o.created_at, ?, ?), c.tier, r.name ORDER BY count(o.id) DESC, substr(o.created_at, ?, ?) ASC, c.tier ASC, r.name ASC LIMIT ?"}
```

- `bindings` 有序（15 项，`Val` 编码）：
  1–2. `1`、`7`（SELECT 中 `substr(month, ?, ?)`）；
  3–4. `1`、`7`（WHERE 中 `substr(month, ?, ?) >= ?` 的截取参数）；
  5. `"2026-04"`（`>=` 筛选值，对应“4 月”下界）；
  6–7. `1`、`7`（WHERE 中 `substr(month, ?, ?) <= ?` 的截取参数）；
  8. `"2026-06"`（`<=` 筛选值，对应“6 月”上界）；
  9. `"Gold"`（客户等级筛选值）；
  10. `"华东"`（发货地区筛选值）；
  11–12. `1`、`7`（GROUP BY 中 `substr(month, ?, ?)`）；
  13–14. `1`、`7`（ORDER BY 中 `substr(month, ?, ?)`）；
  15. `10`（LIMIT 值）。
- `sql` 中只有 `?` 占位符，占位符数量（15）== `bindings` 长度（15），符合参数化契约。
- SQL 语义与意图一致：`WHERE` 覆盖月份闭区间、Gold、华东；`GROUP BY` 三个维度；
  `ORDER BY count(o.id) DESC, month ASC, tier ASC, region ASC`；`LIMIT 10`。

### `./bin/telora run verify -C intent-1`（成功）

stdout：

```
verify ok: {"bindings":[{"Int":1},{"Int":7},{"Int":1},{"Int":7},{"String":"2026-04"},{"Int":1},{"Int":7},{"String":"2026-06"},{"String":"Gold"},{"String":"华东"},{"Int":1},{"Int":7},{"Int":1},{"Int":7},{"Int":10}],"sql":"SELECT count(o.id) AS orders_created, substr(o.created_at, ?, ?) AS order_month, c.tier AS customer_tier, r.name AS origin_region FROM orders AS o INNER JOIN customers AS c ON o.customer_id = c.id INNER JOIN warehouses AS w ON o.warehouse_id = w.id INNER JOIN regions AS r ON w.region_id = r.id WHERE ((((substr(o.created_at, ?, ?) >= ?) AND (substr(o.created_at, ?, ?) <= ?)) AND (c.tier = ?)) AND (r.name = ?)) GROUP BY substr(o.created_at, ?, ?), c.tier, r.name ORDER BY count(o.id) DESC, substr(o.created_at, ?, ?) ASC, c.tier ASC, r.name ASC LIMIT ?"}
```

`verify.telora` 实际完成：
- 同一 Request 重复 lowering，`sql` 与 `bindings` 均逐字节相同 → 确定性契约通过；
- `sql` 占位符数量（15）== `bindings` 长度（15）→ 参数化契约通过；
- 输出同时保留完整 `sql` 与有序 `bindings`。

### `./bin/telora run invalid -C intent-1`（失败，无 stdout Query）

stderr 诊断（`telora.run/v1`）：

```
error: @bin/invalid.telora:8:19: dimension target only reachable via fan-out relation
```

非法组合被整体拒绝：不产生 SQL、不发布 Query（无 stdout 输出）。

### `./bin/telora run invalid -C intent-1 --best-effort`（失败，无 stdout Query）

stderr 诊断（`telora.run/v1`）summary：`status: error`，message 同上
（`dimension target only reachable via fan-out relation`）。普通模式与
best-effort 模式同为失败，符合 GOAL.md 对非法入口的要求；两种模式均无 Query 输出。

### `./bin/telora check @test/intent.telora -C intent-1`（成功）

stdout summary：

```json
{"dependencies":15,"module":"@test/intent.telora","record":"summary","schema":"telora.check/v1","status":"ok"}
```

`tests/intent.telora` 检查：公共类型标注（`QueryRequest`）、合法链路（非空
`sql`/`bindings`）、确定性、参数化。

### `./bin/telora query exports @bin/main.telora -C intent-1`

```json
{"authority":"authoritative","module":"@bin/main.telora","name":"output","record":"export","schema":"telora.query/v1","type":"String"}
```

## 公共模型反馈

- 合法 Request（含筛选、多级排序、Top 10）正常 lower 为完整 Query，输出形状
  `{sql, bindings}` 与契约一致；筛选值（`"2026-04"`/`"2026-06"`/`"Gold"`/`"华东"`）
  与 `limit` 全部进入 `bindings`，`sql` 只有 `?` 占位符。
- 非法 Request（`OrdersCreated + ProductCategory`）以“dimension target only
  reachable via fan-out relation”整体失败，与公共契约组合规则（`ProductCategory`
  仅货品行级可达，订单级只能经发散关系到达因此拒绝）一致，未产生部分 Query 或 SQL。

## 剩余风险

- `OriginRegion` 的语义已由公共契约确认（“订单发货仓库所在的区域”），与意图的
  “发货仓库所属地区”一致；若企业知识后续调整该业务定义，本 Request 需重新核对。
- `subject` 使用固定值 `{tenant: "a4", role: "query-designer"}`；公共面未说明
  subject 对 lowering 输出的影响，当前输出中未见 subject 相关内容。
- `Val` 的公共变体已由查询面文档枚举（`{"Int":n}`、`{"String":...}`、
  `{"Float":f}`、`{"Bool":b}`）；当前实际产生的绑定为 `'Int`（substr 字面量、
  limit）与 `'String`（筛选值），与文档一致。
- facade 模块未导出 `Query` 类型名，契约以形状（`{ sql, bindings }`）描述结果；
  本实现通过字段访问与 codec 编码验证结果形状，未依赖该类型名。
- 非法入口失败依据为 stderr 诊断与无 stdout Query（CLI 文档规定出现 error 即
  非零退出）；验证环境未直接暴露退出码数值。
