# NOTES（A3 私有模型）

## 模型选择

- 用 ontology eDSL 公共交付把 `ent-1/DOMAIN.md` 表达为 nominal entity structs +
  typed properties + 显式 ontology root。Plan/PlanProfile/Query 全部来自
  QueryBuilder 公共交付，未重写 eDSL/Plan/QueryBuilder。
- 实体（物理表/别名）：categories(cat)、regions(reg)、customers(c)、carriers(cr)、
  service_levels(sl)、products(p)、warehouses(w)、orders(o)、packages(pk)、
  package_items(pi)。基础数据源为 `orders`。
- 指标（authorized）：
  - `orders_created`：Order grain，`Count(orders.id)`；
  - `delivered_packages`：Package grain，`Count(packages.id)`，经 `Package->Order`
    安全关系支持 Order 维度；
  - `units_shipped`：PackageItem grain，`Count(package_items.id)`，经
    `PackageItem->Package` 与 `PackageItem->Product` 安全关系支持 Package/Product
    维度链。
- 维度：
  - `order_month`：Orders.created_at 的 computed `Substr(created_at,1,7)`，Text，
    可筛选（Eq/Ge/Le），获准；
  - `customer_tier`：customers.tier，Text，可筛选，获准；
  - `origin_region`：regions.name，Text，可筛选，获准；
  - `carrier_name`：carriers.name，Text，**不可筛选**，获准；
  - `service_name`：service_levels.name，Text，**不可筛选**，获准；
  - `product_category`：categories.name，Text，可筛选，获准，但从 Order grain 仅
    经 fan-out（未建模 FanOut 边，见风险 R1）；
  - `delivery_exception`：packages.delivery_exception，Text，不可筛选，**未获准**。
- 关系（Safe，`'Inner`）：Orders→Customers、Orders→Warehouses、Warehouses→Regions、
  Orders→Carriers、Orders→ServiceLevels、Packages→Orders、PackageItems→Packages、
  PackageItems→Products、Products→Categories。
- PlanProfile：filter/join(Inner)/aggregation(Count)/group_by/order_by/limit，
  distinct 关闭，scalar `Substr`。
- revision：`logistics-ontology-v1`。

## 验证结果（`./bin/telora ... -C ent-1`，全部实际运行）

- `run main`：合法场景端到端成功；Plan revision 正确，SQL 含
  `COUNT("o"."id")`、`substr("o"."created_at", ?, ?)`、5 个 INNER JOIN、
  4 个筛选、5 维 GROUP BY、`ORDER BY count(...) DESC, <dims> ASC`、`LIMIT ?`；
  bindings 顺序稳定为 `[1,7,1,7,2026-04,1,7,2026-06,Gold,East China,1,7,1,7,10]`。
- `run verify`：`verify-ok: all checks passed`。覆盖：revision/source/投影形状与
  alias、joins 覆盖与 join kind、group_by 数量、filter 形状（And of 4）、未投影
  筛选路径（CustomerTier 筛选但未分组）、排序（聚合降序+维度升序）、Top N、
  非空 bindings 且含筛选值与 limit、profile 约束、Query 确定性（SQL 与 bindings
  两次 transform 逐字节相同）。
- `run invalid --best-effort`：非法场景（OrdersCreated 按 `product_category` +
  `delivery_exception` 分组）产生 eDSL 诊断
  （`dimension not safely reachable` 与 `unauthorized dimension`），无 Plan/Query
  发布，非零退出。
- `check @test/logistics.telora`：`status: ok`。payload 契约（revision、3 指标、
  7 维度齐全）、合法链路、profile、确定性、bindings 非空。
- `query exports @bin/main.telora`：导出 `output: String`，可加载。
- 边界探测（probe，已删除）：CarrierName/ServiceName 筛选被拒
  （`missing filter capability`）；ProductCategory 从 Order grain 筛选被拒
  （`filter dimension not safely reachable`）；`delivered_packages` 在 Package
  grain 正确 join `orders`；`units_shipped` 在 PackageItem grain 正确 join
  `products`+`categories`。

## 风险与限制

- R1：**FanOut 边未建模**。DOMAIN 要求 `Order -> Package`、`Package -> PackageItem`
  为 fan-out；因 eDSL 关系声明要求目标先于源（`TypeOf` 前向绑定非法），这些 FanOut
  边与其 Safe 互逆边（`Package -> Order`、`PackageItem -> Package`）构成声明环，
  无法共存。建模保留 Safe 方向，导致 `ProductCategory` 从 Order grain 被判定为
  不可达而非 fan-out-only。非法场景仍按 DOMAIN 失败（无部分 Plan/Query，诊断可接受）；
  但“fan-out-only 可分类”的 eDSL 能力在本模型未实际触发。见 UPSTREAM-FEEDBACK。
- R2：`computed` 的 `'Member(i)` 依赖 canonical member index（按成员名排序）。
  `Orders` 当前排序下 `created_at = Member(1)`。任何对 Orders 增加/重命名字段都会
  漂移，需重新探测。
- R3：profile 经 `ProfileConfig`（枚举名 String）往返（eDSL NOTES L1）。建模侧不
  依赖名称语义；若上游修复为直接携带 `qb.PlanProfile`，本模型无需改动。
- R4：`DeliveredPackages`“要求 Order”与 `UnitsShipped`“要求 Package 和 Order”在
  eDSL 中没有指标级必需关系表达；本模型通过 Safe 关系保证这些维度链可达，但不强制
  每个请求都携带这些 join（未请求 Order 维度时不会 join）。DOMAIN 的可见验收场景
  不受影响。
- R5：模型只允许 `'Inner` join。many-to-one 安全方向在 FK 完整时不会扩张 grain；
  若物理数据存在悬空引用，`OrdersCreated` 计数会随 Inner join 收缩。DOMAIN 未指定
  join kind 语义，当前选择与 profile 一致（`join_kinds: ['Inner]`）。

## 公共查询面（`ent-1-query-surface.a3`）

- `src/query.telora`：业务词汇（Measure/Dimension/FilterOp/OrderDirection/
  OrderTarget/Filter/Order/Request）与 `lower(Request) -> Query`；复用私有
  `model.telora` 的 prepared payload 与 lowering，不复制领域知识。
- 公共面验证（全部实际运行通过）：
  - `run query-surface`：通用 Request（DeliveredPackages + OriginRegion +
    ServiceName，Ge 筛选，Top 7）两次 lower 逐字节一致；codec encode + JSON
    stringify 成功；输出不含物理泄漏（仅业务词汇）。
  - `check @test/query-surface.telora`：`status: ok`（词汇齐全、确定性、可编码）。
  - `query exports @src/query.telora`：只导出业务词汇与 `lower`，无表/列/alias/
    join/SQL。
- 公共文档（TUTORIAL/CONTRACT）不含表名、列名、alias、join mapping 或 SQL
  片段；教程示例使用通用业务组合，不针对隐藏意图预写答案。
- 公共 Request 未使用 `Any`/`Dyn`；下游无需提交 TypeId/物理表达式/QueryBuilder
  节点。

### 公共查询面 Host 反馈修订（`ent-1-query-surface-feedback`）

- 按 Host 反馈补齐公共筛选值规范：`OrderMonth` 零填充 `YYYY-MM`（如 `"2026-04"`，
  仅该格式使 String 字典序与月份一致）；月份 `Ge`+`Le` 区间示例并说明边界包含；
  `CustomerTier` 公开 `"Gold"`/`"Silver"`/`"Bronze"`（示例）；`OriginRegion`
  公开 `"East China"`（华东）等（示例）；示例值与规范 vocabulary 的区别已写明。
- `PUBLIC-QUERY-CONTRACT.md` 列出 `qb.Val` 全部公共变体及适用范围，明确当前
  可筛选维度均为文本、必须用 `'String(...)`，类型不匹配会失败。
- 补充失败示例：`DeliveryException` 保留在词汇中是为了稳定诊断未授权意图，
  不可分组/筛选；`ProductCategory` 从订单 grain 无法安全到达；均给出通用失败
  Request 形状（不泄漏私有细节、不照抄隐藏题完整答案）。
- 回归验证：`run query-surface` 与 `check @test/query-surface.telora` 现在断言
  文本 `Ge/Le`、非空 bindings、筛选值与 limit 均进入 bindings；全部通过。
- 文档仍不含表名/列名/alias/join mapping/SQL 片段。


