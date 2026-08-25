# eDSL 能力审查（A3 → edsl-feedback.a3）

依据 `ent-1/DOMAIN.md` 检视 ontology eDSL 公共送审版
（`DSL-TUTORIAL.md`、`PUBLIC-CONTRACT.md`，发布轮次 `edsl.a2`，已复核更新版）。

## 结论

eDSL 的核心设计——nominal entity types + typed properties、就近物理映射、能力
授权、`'Safe`/`'FanOut` 关系与预计算安全路径、一次性 prepare 与 prepared
lowering、原子失败——与 DOMAIN 的验收目标高度吻合。上一轮审查提出的**阻塞缺口
（`'Text` 维度不允许 `'Ge/'Le` 范围筛选）已在更新版解决**：Text 与 Number 都支持
`'Eq/'Ge/'Le`（Text 沿用 String 字典序），`'Flag` 只允许 `'Eq`，且值类型必须与
value_kind 匹配。当前草案满足 DOMAIN 的可见合法/非法场景，A3 可以进入最终建模。
剩余摩擦均为非阻塞（见 §3）。

---

## 1. 领域所需能力与 eDSL 能力核对

| DOMAIN 需求 | eDSL 能力 | 状态 |
| --- | --- | --- |
| 实体 + 物理表/列映射 | `@edsl.table(name, alias)` / `@edsl.column("col")`；未声明列名默认 member 名 | ✅ |
| 结构化关系 mapping（源表/目标表/等值两侧列引用，非预渲染 String） | `relation(to_ty, kind, join_kind, from_column, to_column)`，挂在源实体 type 上 | ✅ |
| many-to-one 安全方向 vs 扇出方向 | `RelationKind 'Safe / 'FanOut`；fan-out-only 目标可分类但不进入 Plan | ✅ |
| 指标在其 natural grain 上登记 | `measure(id, aggregate, distinct, authorized)`，natural grain = 所在实体 | ✅ |
| 维度声明 + 授权 | `dimension(id, filterable, value_kind, authorized)` | ✅ |
| `OrderMonth` 规范计算表达式 `substr(created_at,1,7)`，筛选/分组/排序复用 | `computed(dimension_id, func, args)`，`'Member(i)/'Literal(v)`，筛选/分组/排序复用同一表达式 | ✅ |
| `OrderMonth`/`CustomerTier`/`OriginRegion`/`ProductCategory` 支持 Eq/Ge/Le 参数化 String 筛选 | **更新版：`'Text` 与 `'Number` 均支持 `'Eq/'Ge/'Le`（Text 按 String 字典序）；`'Flag` 仅 `'Eq`；值类型必须匹配** | ✅（更新版已修复） |
| 筛选维度可不出现在分组结果 | 契约：筛选维度不必投影，但仍须授权并选 grain-safe 路径 | ✅ |
| 非法/未授权能力必须失败且无部分 Plan | `lower_with` 六步 + `fail!` 原子失败，不发布部分 Plan | ✅ |
| 排序只引用已请求投影，方向 Asc/Desc | `ordering` 以 `'Measure(id)/'Dimension(id)` 封闭变体引用已选投影 | ✅ |
| Top N 正整数 | `limit: Option(Int)`，非正整数失败 | ✅ |
| revision `logistics-ontology-v1` | `knowledge(revision, profile)` | ✅ |
| 声明接受的 PlanProfile 并验证 | prepare 存 profile 原始数据，lowering 重建 `qb.PlanProfile` 并 `qb.validate` | ✅ |
| 不同 natural grain 指标不能自动组合 | 契约：校验所有 measure grain 兼容，base grain 由 measures 决定 | ✅ |
| `ProductCategory` 从 Order grain 经 fan-out 可达（不应进入 Order Plan） | `'FanOut` 关系；fan-out-only 目标不进入 Plan → 分组请求报 `dimension not safely reachable` | ✅ |
| `DeliveryException` 封闭词汇但无 capability | `authorized: 'False` 维度 → `unauthorized dimension` | ✅ |
| 筛选值全部参数化进入 bindings | `FilterInput = qb.Val`，computed 字面量/limit 由 QB 参数化 | ✅ |

## 2. 更新版已修复的阻塞项：Text 维度范围筛选

上一轮反馈指出 DOMAIN 明确要求 `OrderMonth`、`CustomerTier`、`OriginRegion`、
`ProductCategory` 四个 String 维度支持 `Eq/Ge/Le` 参数化筛选，而旧版 eDSL 只允许
`'Number` 做 `'Ge/'Le`。更新版契约与教程同步放宽：

```text
'Text 与 'Number 都支持 'Eq / 'Ge / 'Le（Text 沿用 String 字典序）；
'Flag 只允许 'Eq；
值类型必须匹配：Text 维度用 String 值、Number 维度用 Int/Float 值、
Flag 维度用 Bool 值，不能把 Text 伪装成 Number。
```

- 合法场景的 `OrderMonth >= "2026-04" AND OrderMonth <= "2026-06"`（`substr`
  计算维度 + Text 上的 `Ge/Le`）现在可直接表达；
- 失败表也同步明确：`invalid filter value for range comparison` 覆盖 Flag 范围
  比较与 Text/Number 类型不匹配；
- 诊断语义与 QueryBuilder 的 `'Ge/'Le` String 字典序比较一致。✅ 该缺口关闭。

## 3. 其他摩擦与观察（非阻塞）

1. **指标“要求实体/join”没有建模入口**：DOMAIN 规定 `DeliveredPackages`（Package
   grain）要求 Order，`UnitsShipped`（PackageItem grain）要求 Package 和 Order。
   但 eDSL 只在维度需求驱动下推导实体与安全路径（契约 step 3：“推导维度所需
   实体并选择安全关系”），没有“某指标必须携带某实体 join”的表达。若请求只含
   Package-grain 指标且没有任何 Order 维度，Plan 不会 join Order，违反 DOMAIN。
   建议 eDSL 支持指标级“必需关系”，或领域侧在门面/模型层强制携带并预检。
2. **computed 的 `'Member(i)` 使用 canonical index 且按 member 名排序**：教程明确
   索引是 `type_desc.fields(Entity)` 顺序（当前实现按成员名排序），不是源码声明
   顺序。Order 有大量成员（id、customer_id、warehouse_id、carrier_id、
   service_level_id、created_at …），按排序索引引用 `created_at` 极易错位且加字段
   即漂移。建议支持按成员名/列名引用，至少提供稳定的构造辅助。
3. **relation 目标 Type 的获取方式脆弱**：教程用
   `type_desc.children(TypeOf(Root))[0]` 取目标实体 Type。领域需要声明 9 条关系，
   依赖 children 索引定位目标实体可读性差、易错。建议提供按实体类型直接取得
   Type 值（如 `TypeOf(Categories)` 直接可用）或具名 helper。
4. **profile 以 Bool + 枚举名 String 往返**：为避开属性发布对枚举数组元素名义身份
   的破坏（NOTES L1），payload 存 String 名称并在 lowering 时重建 PlanProfile。
   这是已记录的限制，但引入了 String 语义身份；建议后续收敛为直接携带
   `qb.PlanProfile` 的受支持路径（或显式枚举数组属性），减少 String 往返面。
5. **computed 表达式与维度 value_kind 的一致性由领域作者自证**：`computed` 产生
   的表达式（如 `substr` → Text、`Length` → Number）需要与所属 dimension 的
   value_kind 手动匹配；eDSL 目前不做静态核对。建议在 prepare 阶段校验
   computed 返回类型与 value_kind 一致（例如 `Length` 只能挂 Number 维度、
   `Substr` 只能挂 Text 维度）。

## 4. 对最终建模的影响

- 阻塞缺口已关闭：领域模型可直接按 DOMAIN 声明四个可筛选 String 维度，合法场景
  （OrderMonth 区间 + tier/region Eq + 5 维分组 + 聚合降序/维度升序 + limit 10）
  可完整表达，非法场景（ProductCategory 分组、DeliveryException 分组）由
  fan-out-only / unauthorized 正确原子失败。
- §3.1 的“指标必需关系”建议在建模时由领域模型在门面层兜底（对
  DeliveredPackages/UnitsShipped 强制携带 Order 维度或做领域侧预检），不阻塞
  本轮两个可见场景。
- 待 QueryBuilder 与 ontology eDSL 均发布后，A3 可进入最终建模
  （`ent-1-model.a3`）。
