# A4 NOTES：Request 选择与验证结果

## Request 选择（合法意图）

`intent-1/src/request.telora` 中的 `legal_request`，按 `INTENT.md` 逐条映射：

| 意图条款 | Request 字段 |
| --- | --- |
| 已创建订单数 | `measures: ['OrdersCreated]` |
| 2026 年 4 月到 6 月（含首尾） | `filters`: `OrderMonth >= "2026-04"`、`OrderMonth <= "2026-06"`（规范格式零填充 `YYYY-MM`） |
| Gold 客户 | `filters`: `CustomerTier == "Gold"` |
| “华东”地区发货 | `filters`: `OriginRegion == "East China"`（规范词汇，华东） |
| 按创建月份、客户等级、地区分组 | `dimensions: ['OrderMonth, 'CustomerTier, 'OriginRegion]` |
| 订单数降序；并列时月份/等级/地区升序 | `ordering`: `Measure('OrdersCreated) Desc`, `Dimension('OrderMonth) Asc`, `Dimension('CustomerTier) Asc`, `Dimension('OriginRegion) Asc` |
| 只返回前 10 组 | `limit: 'Some(10)` |

所有筛选值按公共契约 §3/§4 的规范词汇提交（`"Gold"`、`"East China"`、`YYYY-MM`），
未替换为相近业务概念。

## 非法意图（忠实表达，等待公共模型拒绝）

`intent-1/src/request.telora` 中四个只使用公共词汇构造的非法 Request：

| 名称 | 表达 | 期望拒绝语义（契约 §8） |
| --- | --- | --- |
| `illegal_fanout_request` | `OrdersCreated` + `dimensions: ['ProductCategory]`（保留商品类别与指标 grain） | dimension not safely reachable |
| `illegal_zero_limit_request` | `limit: 'Some(0)` | limit must be a positive integer |
| `illegal_unrequested_order_request` | ordering 含 `Dimension('CarrierName)`（未请求投影） | unrequested ordering target |
| `illegal_bad_filter_type_request` | 文本维度 `OriginRegion` 传 `'Int(5)` | invalid filter value |

`src/bin/invalid.telora` 对每个请求调用公共 `lower`；lower 按预期失败时失败自然传播，
若意外成功则显式 `fail!`（带外失败），绝不发布 Query。

## 真实命令输出

### `./bin/telora run main -C intent-1`

```json
{"bindings":[{"Int":1},{"Int":7},{"Int":1},{"Int":7},{"String":"2026-04"},{"Int":1},{"Int":7},{"String":"2026-06"},{"String":"Gold"},{"String":"East China"},{"Int":1},{"Int":7},{"Int":1},{"Int":7},{"Int":10}],"sql":"SELECT count(\"o\".\"id\") AS \"m0\", substr(\"o\".\"created_at\", ?, ?) AS \"d0\", \"c\".\"tier\" AS \"d1\", \"reg\".\"name\" AS \"d2\" FROM \"orders\" AS \"o\" INNER JOIN \"customers\" AS \"c\" ON \"o\".\"customer_id\" = \"c\".\"id\" INNER JOIN \"warehouses\" AS \"w\" ON \"o\".\"warehouse_id\" = \"w\".\"id\" INNER JOIN \"regions\" AS \"reg\" ON \"w\".\"region_id\" = \"reg\".\"id\" WHERE (substr(\"o\".\"created_at\", ?, ?) >= ? AND substr(\"o\".\"created_at\", ?, ?) <= ? AND \"c\".\"tier\" = ? AND \"reg\".\"name\" = ?) GROUP BY substr(\"o\".\"created_at\", ?, ?), \"c\".\"tier\", \"reg\".\"name\" ORDER BY count(\"o\".\"id\") DESC, substr(\"o\".\"created_at\", ?, ?) ASC, \"c\".\"tier\" ASC, \"reg\".\"name\" ASC LIMIT ?"}
```

bindings 顺序解读（15 个参数，全部为 `?` 占位符对应的有序值）：

| index | 值 | 对应 |
| --- | --- | --- |
| 0,1 | 1,7 | `substr(created_at, ?, ?)` 偏移常量（d0 投影） |
| 2,3 | 1,7 | `substr(created_at, ?, ?)` 偏移常量（WHERE 第一个） |
| 4 | `"2026-04"` | 月份下界（`>= ?`） |
| 5,6 | 1,7 | `substr(created_at, ?, ?)` 偏移常量（WHERE 第二个） |
| 7 | `"2026-06"` | 月份上界（`<= ?`） |
| 8 | `"Gold"` | 客户等级（`= ?`） |
| 9 | `"East China"` | 发货地区（`= ?`） |
| 10,11 | 1,7 | `substr(created_at, ?, ?)` 偏移常量（GROUP BY） |
| 12,13 | 1,7 | `substr(created_at, ?, ?)` 偏移常量（ORDER BY） |
| 14 | 10 | Top N（`LIMIT ?`） |

SQL 文本不内联任何动态值；`ORDER BY count(...) DESC, substr(...) ASC, tier ASC,
region ASC LIMIT ?` 稳定表达指标降序 + 三项维度升序。

### `./bin/telora run verify -C intent-1`（退出 0）

```
verify ok: repeated lowering byte-identical; sql has placeholders only; ordered bindings carry month bounds/tier/region/top10; ordering is measure DESC then three dims ASC
```

### `./bin/telora run invalid -C intent-1`（应失败，非零退出）

```
error: @bin/invalid.telora:25:14: dimension not safely reachable
```

最直接原因：`OrdersCreated` 与 `ProductCategory` 组合被拒绝，无 Query。

### `./bin/telora run invalid -C intent-1 --best-effort`（应失败，summary status error）

收集到四个独立诊断，与契约 §8 失败语义一致，且均无部分 Query：

- `dimension not safely reachable`（fan-out：订单 grain + ProductCategory 分组）
- `limit must be a positive integer`（`'Some(0)`）
- `unrequested ordering target`（CarrierName 未请求）
- `invalid filter value`（文本维度传 `'Int`）

### `./bin/telora check @test/intent.telora -C intent-1`（退出 0）

```
{"dependencies":14,"module":"@test/intent.telora","record":"summary","schema":"telora.check/v1","status":"ok"}
```

### `./bin/telora query exports @bin/main.telora -C intent-1`

```json
{"authority":"authoritative","module":"@bin/main.telora","name":"output","record":"export","schema":"telora.query/v1","type":"String"}
```

## 剩余风险

- `lower` 的返回类型 `qb.Query` 不由公共 facade 导出（契约 §9 只导出业务词汇、Request
  与 lower）。本交付物通过字段访问（`sql` / `bindings`）与 `std/codec` 序列化使用该
  值，未命名其类型；公共文档未显式列出 Query 的公开字段，字段名是从真实输出
  JSON 得到的。
- bindings 中的 substr 偏移常量（`1,7`）是 computed 常量参数，随动态值一起进入
  bindings，符合契约 §7 确定性保证（同 Request 每次逐字节相同）。
- 月份上下界/等级/地区/Top10 的位置断言（index 4/7/8/9/14）来自真实输出；契约保证
  同一 Request 的 lowering 输出稳定，因此 verify 的断言稳定。
- 严格 `run invalid` 只展示第一个拒绝（fan-out）；`--best-effort` 展示全部四个诊断。
