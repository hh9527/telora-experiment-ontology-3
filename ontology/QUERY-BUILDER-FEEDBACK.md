# QueryBuilder 公共草案检视意见（A2 反馈）

本文件是 A2 对 QueryBuilder 公共候选（`query-builder/QUERY-BUILDER-TUTORIAL.md`
与 `query-builder/PUBLIC-CONTRACT.md`）的能力审查结果，依据
`ontology/DESIGN.md` 逐项核对。审查基于公共教程与公共契约文本，并结合在
ontology crate 中对公共 API 的实际运行验证（临时 scratch 模块，已验证后删除）。
未读取 QueryBuilder 的设计、源码、tests 或 notes。

## 总体结论

QueryBuilder 公共候选满足 `ontology/DESIGN.md` 的算子与 profile 需求，没有阻塞性
缺口。Plan 形状、封闭算子 vocabulary、`PlanProfile` 能力声明与纯验证机制与 eDSL
的 lowering 边界一致；`Substr(attribute, 1, 7)` 字面量绑定化等关键要求已实测通过。
以下列出逐项核对、实测记录与需要 eDSL 侧承担的边界。

## 逐项核对（DESIGN.md -> QueryBuilder 能力）

| DESIGN.md 要求 | QueryBuilder 公共能力 | 结论 |
| --- | --- | --- |
| Plan 保留 ontology revision | `Plan.revision: String`，原样保留，不参与验证/具体化 | 满足 |
| 基础数据源 | `Plan.source: Source`（表名 + 别名），每源必须有别名 | 满足 |
| 有序 measure/dimension 投影 | `Plan.projections: Array(Projection)`，声明顺序保留到 SQL | 满足 |
| 每个成功请求恰有一个对应投影 | 投影是扁平数组，eDSL 侧逐请求映射为一条 projection | 满足（eDSL 组装） |
| 与维度一致的 grouping | `Plan.group_by: Array(Expr)` | 满足（eDSL 保证覆盖） |
| 按规范顺序选择的关系与 mapping | `Plan.joins: Array(Join)`，等值列对 `EquiCondition`，join 有序 | 满足（eDSL 展开路径） |
| 维度表达式用受控标量算子，字面量绑定化 | 封闭 `ScalarFunction`；`Substr` 2/3 参；字面量经 `lit(Val)` 进 bindings | 满足，已实测 |
| Plan 完成后必须 profile 验证 | `validate(Plan, PlanProfile) -> Result(Plan, ValidationIssue)`，纯验证 | 满足 |
| PlanProfile 只收窄不改变算子语义 | profile 是能力声明；`with_join_kinds`/`with_scalar_functions`/`with_aggregate_functions` 派生收窄；`allow_distinct` 只约束 `AggCall.distinct` | 满足 |
| 不得预渲染 SQL / 任意 builder 回调 / String 反查 | join 只接受结构化等值列对；Expr 是封闭 enum；运行时值全部进 bindings；公共 API 无 Any/Dyn/native | 满足 |
| 公共边界精确类型 | `Val` 封闭（String/Int/Float/Bool，不含 Bytes）；`Ident` 与 `Val` 分离 | 满足 |
| 确定性 | 同一合法 Plan 逐字节相同 sql/bindings | 满足 |
| 失败原子性 | `transform_sqlite` 违规即 `fail!`，不发布部分 Query；`validate` 不 `fail!`、无副作用 | 满足 |

## 实测验证记录（ontology/src 临时模块，已清理）

- 教程 my_plan 在 `standard_profile` 下 `validate` 返回 `'Ok`；在
  `select_profile` 下被拒（join/group/agg/order/limit 全部越界）。
- `with_join_kinds(standard_profile, ['Inner])`：`'Left` join 被拒，诊断
  `Profile: a join kind is not allowed by profile`；`'Inner` join 通过。
- `with_scalar_functions(standard_profile, ['Eq, 'Ne])`：投影含 `'Gt` 被拒，
  诊断 `Profile: a scalar function is not allowed by profile`。
- `transform_sqlite` 输出与教程一致：
  `SELECT o.id AS order_id, ... INNER JOIN customers AS c ON o.customer_id = c.id WHERE (o.total > ?) GROUP BY ... ORDER BY ... DESC LIMIT ?`，
  bindings `['Int(100), 'Int(20)]`（LIMIT 也绑定化）。
- `Substr(created_at, 1, 7)` 渲染 `substr(o.created_at, ?, ?)`，bindings
  `['Int(1), 'Int(7)]` —— DESIGN.md 的字面量绑定化要求成立。
- 结构违规分类：空投影 -> `Structure: plan must have at least one projection`；
  `limit: 'Some(-1)` -> `Structure: limit must be a non-negative integer`。
- 公共 exports（`query-builder/lib.telora`）与 PUBLIC-CONTRACT.md 一致，包括
  `read_profile`、`max_expr_depth = 32`。

## 边界与 eDSL 侧应对（非阻塞）

1. **标识符急切校验**：`ident`/`source`/`col_ref`/`col_expr` 构造器在非法输入时
   `fail!`（已实测 `ident("1bad")` 直接失败）。因此 `validate` 的 `'Identifier`
   类别在公共构造器路径下几乎不可达，主要是防御性检查。eDSL 在把物理列名写入
   Plan 前必须保证/映射为单段 `[A-Za-z_][A-Za-z0-9_]*` 标识符；物理名不符合规则
   的列应在 ontology 的 structured mapping 中给出合法别名，而不是期望 validate
   兜底。

2. **单段标识符限制**：不支持 schema 限定名。ontology 数据源的物理限定必须由
   mapping 归约为单段名称；eDSL 公共边界内不出现原始物理限定名。

3. **`group_by` 语义由 eDSL 保证**：QB 只做结构约束，不校验非聚合投影是否都被
   group_by 覆盖。eDSL 组装 Plan 时须保证所有 dimension 投影与 measure 基点属性
   进入 group_by，并在 `verify.telora` 中断言。

4. **grain-safe / fan-out 与路径选择是 ontology 职责**：QB 的 `Join` 只有
   `'Inner`/`'Left` + 等值条件，不表达 fan-out 语义、不校验 grain 兼容。eDSL 的
   一次性准备阶段负责关系图验证、安全路径选择（最短边优先、目录索引字典序、
   最大深度 8、有向环稳定）与共享边去重，再展开为有序 join 列表。QB 的扁平有序
   joins 数组可以表达链式路径（后续 join 条件可引用先前 join 右源别名）。

5. **多 measure grain 兼容由 eDSL 拒绝**：`Plan` 只有单一基础源。多个基点不同的
   measure 必须先在 eDSL 层判定 grain 兼容，否则在发布 Plan 前 `fail!`；QB 不
   提供跨 grain 校验。

6. **`Val` 不含 Bytes**：ontology 稳定 JSON codec/schema 与 Plan 字面量均不携带
   Bytes；二进制需求记录为模型边界（与 TELORA.md 一致）。

7. **表达式深度上限 32**：`max_expr_depth = 32`。维度受控表达式应保持浅层；eDSL
   构造受控表达式时不做深度累积。

8. **`allow_distinct` 只约束 `AggCall.distinct`**：无顶层 `SELECT DISTINCT` 算子。
   eDSL 若需要去重能力，只能在 profile 内用 `count(distinct col)` 等聚合形态表达，
   或在 ontology 侧建模为受控能力并明确不支持顶层去重。

9. **`revision` 契约**：QB 明确 `Plan.revision` 由调用方持有、原样保留、不参与
   验证/具体化，且不得用额外字段或外部备注绕过。eDSL 把 ontology 的 opaque
   String revision 原样放入 Plan，不使用它承载语义。

## 对 QueryBuilder 的建议（可选，不阻塞）

- 教程可补充说明标识符在构造器处急切校验、`validate` 的 `'Identifier` 主要作为
  防御；以及 `allow_joins`/`join_kinds`、`allow_filter` 等字段的精确交互
  （当前只能从行为推断）。
- 可考虑在文档中明确 join 数组支持链式路径（后续 join 条件可引用先前右源别名），
  这对“非基点需求路径覆盖”是必要的表达能力。

## 结论

QueryBuilder 公共候选可作为 ontology eDSL 的 Plan/PlanProfile/Query 依赖。eDSL
在 lowering 时承担关系图验证、grain 兼容、路径选择、group_by 覆盖等语义职责，
QB 承担算子构造、profile 收窄与纯验证。后续 `edsl.a2` 将据此实现
`ontology/src/`。
