# QueryBuilder 公共草案检视意见（A2）

检视对象：`query-builder/QUERY-BUILDER-TUTORIAL.md` 与
`query-builder/PUBLIC-CONTRACT.md`（qb.a1 当前修订轮次）。
对照基准：`ontology/DESIGN.md`（EnterpriseKnowledge eDSL 设计契约）。

检视范围：只覆盖 QueryBuilder 的公共教程与公共契约中与 A2 eDSL 直接相关的
**Plan 算子和 PlanProfile 能力**；不读取 QueryBuilder 设计、源码、tests 或 notes，
不涉及 QueryBuilder 内部实现。

## 结论摘要

本轮修订已解决上一轮检视提出的全部问题（B1、B2、C1–C5），公共草案现在足以支撑
A2 依据 DESIGN.md 实现 EnterpriseKnowledge eDSL 的 Plan 组装与 profile 验证：
ORDER BY 可结构化引用聚合结果（指标降序可表达）、limit 明确正整数且带
`structure` 失败、profile 细化数组语义与单筛选写法均已文档化、joins 顺序被
确认为规范关系顺序。剩余观察均为非阻塞备注（R1–R5），不要求放行前修订。

## 一、上一轮问题的修订确认

- **B1（聚合排序）已解决**：`OrderItem.expr` 由 `ValueExpr` 扩展为 `SelectExpr`
  （PUBLIC-CONTRACT §2），教程 §2 新增"排序可以引用聚合结果（Top N）"，示例直接
  展示聚合降序 + 维度升序；`operators(plan)` 明确覆盖投影与排序表达式中的聚合、
  distinct 与 scalar 能力（PUBLIC-CONTRACT §3），profile 越界可被正确捕获。
- **B2（limit 契约）已解决**：教程 §2 与 PUBLIC-CONTRACT"limit 契约"一致规定
  `limit: Option(Int)` 必须是正整数，`validate` 与 `transform_sqlite` 拒绝
  `limit <= 0`（`structure: limit must be a positive integer`），避免 SQLite
  `LIMIT -1` 退化；`'None` 表示不限制。与 DESIGN.md"可选正整数、非正整数必须
  诊断失败"一致。
- **C1（profile 空数组语义）已解决**：教程 §1 与 PUBLIC-CONTRACT"细化数组语义"
  明确白名单数组为空表示该类能力均不允许（`join_kinds: []`、`aggregate_functions:
  []`、`scalar_functions: []`）。
- **C2（单筛选不套 And）已解决**：教程 §2"filter 与布尔表达式"明确单个筛选直接写
  具体 `BoolExpr`；`'And`/`'Or` 至少两个元素，违反为
  `structure: AND/OR requires at least two operands`。
- **C3（order_by 表达式边界）已解决**：教程 §4"order_by 表达式边界"与
  PUBLIC-CONTRACT"filter 与 join 契约"明确 QueryBuilder 不强制"只能排序已选
  投影"，该约束由 eDSL 在构造 Plan 时把关。
- **C4（教程示例不一致）已解决**：§1 profile 示例已改为 `allow_distinct: 'True`，
  与 §2/§4 使用 `distinct: 'True` 的 Plan 一致。
- **C5（joins 顺序）已解决**：教程 §2"joins 数组顺序"与 PUBLIC-CONTRACT 明确
  `joins` 数组顺序就是规范的关系选择与渲染顺序，等值条件按 `on` 数组顺序以
  `AND` 连接。

## 二、满足 DESIGN.md 的确认项（当前修订）

- D1 基础数据源 + 有序 join 等值条件：`source` + `joins: Array(Join)`，`on` 为
  有序 `EquiCondition`；顺序即规范关系顺序，可承载 DESIGN.md "按规范顺序选择的
  关系和 mapping"。
- D2 有序投影：`projection: Array(ProjectItem)`，`SelectExpr = 'Value / 'Agg`。
- D3 与维度一致的 grouping：`group_by: Array(ValueExpr)` 有序，可容纳维度列与
  `'Scalar` 计算表达式；不含聚合（聚合只允许出现在投影与排序中）。
- D4 有序 filter：`filter: Option(BoolExpr)` + `'And(Array(BoolExpr))`，多个维度
  筛选按请求顺序组合；`'Eq/'Ge/'Le` 覆盖 DESIGN.md 的 Eq/Ge/Le，支持 computed
  dimension 范围筛选。
- D5 ordering/limit：`order_by: Array(OrderItem)` 有序、`expr: SelectExpr`、
  `dir: 'Asc/'Desc`，可排序值表达式或聚合结果；`limit: Option(Int)` 正整数 Top N。
- D6 绑定值类型：`Val = 'String/'Int/'Float/'Bool`，覆盖筛选值、Substr 字面量与
  limit；所有运行时值进入 bindings，SQL 文本不承担 escape。
- D7 标量受控计算：`ScalarCall` + `'Substr` 严格 2/3 参，`'Value('Int(...))` 等
  字面量按绑定值 lower，符合 DESIGN.md "Substr(attribute, 1, 7) 的字面量必须
  lower 为绑定值，不能保存预渲染 SQL"。
- D8 profile 能力声明：`PlanProfile` 显式枚举允许能力；"profile 只收窄、不改变
  算子语义，同一 Plan 在不同（都接受它的）profile 下产生完全相同的 Query" 与
  DESIGN.md 一致。
- D9 profile 验证：`operators(plan)` / `plan_within_profile` / `profile_accepts` /
  `validate` 足以实现 "验证 Plan 只使用 plan_profile 接受的能力"；`validate`
  失败即 `fail!`，不发布部分结果。
- D10 确定性具体化：`transform_sqlite` / `build_query` 逐字节确定、bindings 顺序
  与 SQL 出现顺序一致，可供 eDSL 示例展示端到端 Query；eDSL 不会把 SQLite 细节
  写回方言中立 Plan 的语义。
- D11 公共边界：无 `Any`/`Dyn`/native 擦除，标识符与用户值类型分离，符合
  DESIGN.md 公共边界要求。

## 三、非阻塞备注（不要求放行前修订）

- R1 computed dimension 的筛选/排序/分组表达式必须与投影复用同一规范
  `ScalarCall`（DESIGN.md 要求）。QueryBuilder 不要求、也不会去重这些表达式；
  字面量参数会在投影与 filter/order_by 中各自出现并各自进入 bindings，顺序仍
  由 SQL 出现顺序决定，保持确定性。该一致性是 eDSL 构造不变量。
- R2 `OperatorUse` 的数组字段（`join_kinds`、`aggregate_functions`、
  `scalar_functions`）语义上是"使用到的能力集合"。同一聚合同时出现在投影与
  排序中时按一个能力计即可（子集判定不受影响）。建议在契约里加一句"数组为
  去重后的使用集合，顺序无语义"，避免实现方与调用方对重复项产生分歧。
- R3 `group_by` / `filter` 不包含 `'Agg`（聚合只允许出现在投影与排序中），
  与 DESIGN.md "排序表达式只能从已解析的投影构造" 的受控边界一致；A2 的排序
  表达式只会从已解析的投影（含聚合 measure 与 computed dimension 的规范表达式）
  构造。
- R4 顶层 `SELECT DISTINCT` 不提供、`allow_distinct` 只约束聚合 distinct，
  已文档化；A2 不依赖顶层 DISTINCT。
- R5 `AggCall.arg` 不允许嵌套聚合、`Val` 不含 Bytes，均符合 DESIGN.md 标准算子
  封闭边界与 eDSL 绑定值需求。

## 四、结论

当前 QueryBuilder 公共草案（教程 + 契约）满足 DESIGN.md 对 Plan 算子与
PlanProfile 能力的要求，A2 可以据此实现 EnterpriseKnowledge eDSL：
prepared `Fn(Request) -> Plan` 组装、路径/join 规范顺序、聚合 measure 与
computed dimension 的投影/筛选/排序、profile 验证，以及示例中的端到端
SQLite Query 展示。R1–R5 由 A2 在 eDSL 侧自行保证或建议 QueryBuilder 在后续
文档轮次补充说明，不阻塞放行。
