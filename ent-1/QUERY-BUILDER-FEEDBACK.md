# QueryBuilder 能力审查（A3 → qb-feedback.a3）

依据 `ent-1/DOMAIN.md` 检视 `query-builder/` 公共候选
（`QUERY-BUILDER-TUTORIAL.md`、`PUBLIC-CONTRACT.md`，发布轮次 `qb.a1`，已复核更新版）。

## 结论

QueryBuilder 的标准算子 vocabulary 覆盖了物流履约领域所需的全部 Plan 形状。上一轮
审查提出的**阻塞缺口（`order_by` 无法排序聚合结果）已在更新版解决**：`OrderItem.expr`
现在是 `SelectExpr`，`ORDER BY COUNT(...) DESC, <dims> ASC` 可直接结构化表达。当前
草案满足 DOMAIN 的可见合法场景与非法场景验收要求，A3 可以进入最终建模。

---

## 1. 领域所需算子与 Plan 形状核对

DOMAIN 的规范 Plan 必须足以被确定地转换为 SQL，且 transform 不需要反查模型。
逐项核对（基于更新版草案）：

| DOMAIN 需求 | 所需算子/Plan 形状 | QueryBuilder 草案 | 状态 |
| --- | --- | --- | --- |
| `OrdersCreated` = `COUNT(orders.id)` | 单参数聚合 `Count`，arg 为列引用 | `AggCall {func:'Count, arg:'Column(...)}` | ✅ |
| `OrderMonth` = `substr(orders.created_at,1,7)` | 3 参 `Substr`，参数可为列/绑定值 | `ScalarCall {func:'Substr, args:[Column, Value(Int), Value(Int)]}`（严格 2/3 参） | ✅ |
| `CustomerTier`/`OriginRegion`/`CarrierName`/`ServiceName` | 直列投影 | `'Column(ColumnRef)` → `ProjectItem` | ✅ |
| 筛选维度（Eq/Ge/Le，参数化 String binding） | 比较 + 绑定值 | `'Compare({op:'Eq/'Ge/'Le, ...})`，右端 `'Value('String(...))`；BoolExpr 可 `'And` 组合（≥2 项） | ✅ |
| 筛选维度可不投影、可不分组 | filter 与 projection/group_by 相互独立 | filter 为独立 `Option(BoolExpr)`，可引用任意已 join 别名 | ✅ |
| many-to-one 安全关系链（Order→Customer、Order→Warehouse→Region、Order→Carrier、Order→ServiceLevel 等） | 有序多 join，结构化等值条件 | `joins: Array(Join{kind, table, on:[EquiCondition{left,right}]})`；数组顺序即渲染顺序，链式 join 可引用先前别名 | ✅ |
| 物理 mapping 为结构化（源表/目标表/两侧列引用），非预渲染 String | Plan 内结构化关系表达 | `Join`/`EquiCondition` 正是该形状 | ✅ |
| group by 维度（含 `substr` 表达式） | `group_by: Array(ValueExpr)` | `ValueExpr` 含 `'Scalar`，可按 substr 表达式分组；聚合不得出现在 group_by（与 SQL 语义一致） | ✅ |
| 按订单数降序并以维度升序稳定打破并列 | `ORDER BY` 排序聚合结果 | **`OrderItem.expr: SelectExpr`**，`{expr:'Agg({func:'Count,...}), dir:'Desc}` + `{expr:'Value('Column(...)), dir:'Asc}` | ✅（更新版已修复） |
| Top N（正整数 limit，入 bindings） | `limit: Option(Int)` | 正整数契约，`limit <= 0` 拒绝（`structure: limit must be a positive integer`） | ✅ |
| revision 固定 `logistics-ontology-v1` | 不透明 `revision: String` | ✅ |
| 声明接受的 PlanProfile | 能力声明并验证 `operators(plan) <= profile` | `PlanProfile` + `plan_within_profile`/`validate`；白名单细化数组为空表示该类均不允许 | ✅ |
| 同 Plan 逐字节相同 Query、动态数据全在 bindings | 确定性具体化 | `transform_sqlite` 纯确定；bindings 按 SQL 出现顺序；SQL 文本只用 `?` | ✅ |
| 非法 Plan 无部分 Query | 失败契约 | `profile:`/`structure:`/`transform:` 前缀，无部分输出 | ✅ |

## 2. 更新版已修复的阻塞项：聚合排序

上一轮反馈指出合法场景需要 `ORDER BY COUNT(...) DESC, <dim1> ASC, <dim2> ASC, ...`，
而旧版 `OrderItem.expr: ValueExpr` 无法表达。更新版：

```telora
type OrderItem = struct { expr: SelectExpr, dir: OrderDir };
```

`SelectExpr = 'Value(ValueExpr) | 'Agg(AggCall)`，因此规范 Plan 可以直接：

```telora
order_by: [
    {expr: 'Agg({func: 'Count, arg: 'Column({alias: "o", column: "id"}), distinct: 'False}), dir: 'Desc},
    {expr: 'Value('Column({alias: "c", column: "tier"})), dir: 'Asc},
    ...
]
```

且 `operators(plan)` 会把排序表达式中的聚合/distinct/scalar 纳入 OperatorUse 并受
profile 约束，保证“排序中的聚合能力不能绕过 profile”。✅ 该缺口关闭。

## 3. 其他摩擦与观察（非阻塞）

1. **绑定值包含 substr 常量参数**：`substr(created_at, 1, 7)` 的 `1`、`7` 也会成为
   bindings（教程示例 bindings 含 substr 的 `1, 3`）。领域侧需把这两个常量位置纳入
   “bindings 顺序稳定”的断言。
2. **join kind 与 grain 安全**：QueryBuilder 不感知 grain/扇出方向，这是领域模型的
   职责边界，符合“领域无关”定位。领域侧须在构造 Plan 前按 DOMAIN 的 many-to-one
   安全方向剪枝（Order→Package、Package→PackageItem 不允许），QueryBuilder 无需
   增加扇出保护。
3. **“只排序已选投影”由 eDSL 把关**：契约明确 QueryBuilder 不强制 order_by 只能引用
   已选投影；公共查询面要求“只引用已请求投影的排序”，因此领域/公共 facade 需在
   构造 Request/Plan 时自行约束，不依赖 QueryBuilder。
4. **非法场景职责**：`ProductCategory` + `DeliveryException` 分组必须在领域侧因
   capability / grain 规则失败，且不进入 QueryBuilder；QB 的失败契约只需保证合法
   但越界的 Plan 不产生部分 Query。当前草案满足。
5. **`Val` 无 Bytes**：DOMAIN 筛选值均为 String（月份、tier、region），无影响。
6. **细化数组语义**：`join_kinds`/`aggregate_functions`/`scalar_functions` 为空表示
   该类均不允许；领域 profile 应显式给出白名单（`['Inner]`/`['Count]`/`['Substr]`），
   不要依赖 `full_profile()` 的放开默认。

## 4. 对最终建模的影响

- 阻塞缺口已关闭：可直接按 §1 的 Plan 形状建模。profile 声明
  `allow_filter`/`allow_join`/`join_kinds:['Inner]`/`allow_aggregation`/
  `aggregate_functions:['Count]`/`allow_distinct:'False`/`allow_group_by`/
  `allow_order_by`/`allow_limit`/`scalar_functions:['Substr]`。
- 排序表达式使用 `SelectExpr`，聚合降序 + 维度升序均可表达；注意排序中的聚合与
  投影中的聚合保持同一表达式，维持 bindings 顺序确定性。
- 待 QueryBuilder 与 ontology eDSL 均发布后，A3 可进入最终建模（`ent-1-model.a3`）。
