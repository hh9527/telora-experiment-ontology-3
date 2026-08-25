# UPSTREAM-FEEDBACK（A3）

最终建模（`ent-1-model.a3`）期间观察到的 QueryBuilder / eDSL 使用摩擦。
分区记录；均为非阻塞（建模已完成并验证）。

## QueryBuilder

1. **教程示例的 profile 与 Plan 曾经不一致**：早期版本教程 §1 示例 `allow_distinct: 'False`
   而 §2 Plan 使用 `distinct: 'True`。已在上游更新版修正为 `allow_distinct: 'True` 且
   排序示例可被 profile 接受。无需建模侧规避。
2. **order_by 聚合排序曾缺失**：早期 `OrderItem.expr: ValueExpr` 无法表达
   `ORDER BY COUNT(...) DESC`。更新版已改为 `SelectExpr`，阻塞关闭。当前建模直接使用
   `'Agg` 排序表达式，`operators(plan)` 会把排序中的聚合纳入 profile 校验。
3. **bindings 含 substr 常量参数**：`substr(created_at, 1, 7)` 的 `1`、`7` 也进入
   bindings（SQL 出现顺序）。领域侧 verify 断言按此事实编写：bindings 顺序稳定，
   同 Plan 两次 transform 逐字节一致。
4. **聚合表达式重复**：合法 Plan 中 `count("o"."id")` 同时出现在 SELECT 与 ORDER BY，
   `substr(...)` 出现在 SELECT/GROUP BY/ORDER BY/WHERE。QueryBuilder 对同一表达式
   不做去重（bindings 也重复出现，如 `1,7` 出现 4 次）。可接受但消耗绑定槽位；
   领域侧按契约接受，不做假设。

## eDSL

1. **声明顺序约束导致无法同时声明互逆 Safe/FanOut 关系**：`relation` 的目标 Type 必须
   先于源实体声明（`TypeOf` 前向绑定非法）。领域同时需要 `Package -> Order`（Safe）与
   `Order -> Package`（FanOut）、`PackageItem -> Package`（Safe）与
   `Package -> PackageItem`（FanOut），构成声明环，无法共存。建模选择保留 Safe 方向
   （指标 grain 语义所需），省略 FanOut 方向；后果是 `ProductCategory` 从 Order grain
   被判定为**不可达**（`dimension not safely reachable`）而非 fan-out-only 分类。
   非法场景仍正确失败（见 NOTES §风险），但期望 eDSL 支持显式 FanOut 边或消除
   目标先于源的限制。
2. **computed 的 `'Member(i)` 使用 canonical index（按 member 名排序）**：教程明确该
   索引是 `type_desc.fields(Entity)` 顺序，不是源码声明顺序。建模用 probe 确认
   `Orders` 排序为 `carrier_id, created_at, customer_id, id, service_level_id,
   warehouse_id`，因此 `created_at` 是 `Member(1)`。加字段即漂移，脆弱；建议支持
   按成员名引用。
3. **关系目标 Type 获取依赖 `type_desc.children(TypeOf(X))[0]`**：教程给出的取实体
   Type 的方式依赖 children 索引，可读性差且易错（用 probe 确认其返回实体 Type ref）。
   建议提供更直接的具名 helper。
4. **profile 以 Bool + 枚举名 String 往返**：prepare 将 `PlanProfile` 转为
   `ProfileConfig`（枚举名 String），lowering 时重建；属于 NOTES L1 的既有限制。
   建模侧不依赖 profile 名称语义，只依赖最终 `qb.validate`。
5. **未投影筛选路径可表达**：`CustomerTier` 筛选但不分组/投影时，lowering 仍选择
   `customers` join 并保留 filter，验证通过。这是 DOMAIN 明确要求的能力，eDSL 覆盖。

## 对 Host 的建议

- QueryBuilder 与 eDSL 的更新版已解决建模前的两个阻塞项（order_by 聚合排序、
  Text 维度 `Ge/Le`）；本轮不需要再改动公共交付即可完成验收场景。
- 长期建议：eDSL 提供按成员名引用 computed 参数、更直接的实体 Type helper、
  并允许 FanOut 边与 Safe 边共存，降低领域建模的脆弱面。
