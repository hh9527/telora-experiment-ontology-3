# EnterpriseKnowledge eDSL 公共契约

本文件描述 `ontology` 的稳定公共类型、能力与保证：企业如何用 nominal entity
types 与 typed properties 表达 `EnterpriseKnowledge`，以及 metadata 如何被一次性
编译为 prepared `Fn(QueryRequest) -> qb.Plan`。Plan、PlanProfile 与 Query 由
QueryBuilder 公共交付提供；本 eDSL 不定义替代 Plan，不负责 `Plan -> Query`，
也不包含任何企业领域事实（领域事实只在示例知识 `example.telora` 中出现）。

## 导入边界

eDSL 核心模块：`@src/ontology.telora`。示例知识：`@src/example.telora`。

```telora
import "@src/ontology.telora" as ont;
import "@src/example.telora" { prepared };
```

## 输入契约（企业作者提供）

1. **能力 TypeId**：每个 measure/dimension 声明为一个具名空 Struct，作为名义
   身份（capability TypeId）。`alias` 只是 SQL 渲染名，不承担身份。
2. **实体类型**：具名 Struct；用 `@ont.source(table, alias)` 声明基础数据源；
   用 `@ont.key` 标记 key 字段；物理列用 `@ont.column(name)` 就近映射。
3. **局部事实**（typed property，就近写在字段/类型上）：
   - `@ont.measure(Cap, alias, aggAtom)`：字段级指标；
   - `@ont.measure_filtered(Cap, alias, aggAtom, opAtom, kindAtom)`：带受控过滤
     输入的指标；
   - `@ont.entity_measure(Cap, alias, aggAtom)`：类型级指标（COUNT(*) 等）；
   - `@ont.dimension(Cap, alias)`：字段级属性维度（只分组，不可筛选）；
   - `@ont.dimension_typed(Cap, alias, kindAtom)`：带类型筛选输入的维度
     （filter 输入必须匹配 `'IntKind/'FloatKind/'StringKind/'BoolKind`）；
   - `@ont.computed_dimension(Cap, alias, fnAtom, [args...])`：受控计算维度
     （只分组，不可筛选）；
   - `@ont.computed_dimension_typed(Cap, alias, fnAtom, [args...], kindAtom)`：
     带类型筛选输入的 computed 维度（筛选复用其规范表达式，不退回原始列、
     不复制 capability）；
   - `@ont.relation(TargetType, 'Safe | 'FanOut)`：字段级关系（外键到目标实体
     key）；`'Safe` 保持 grain，`'FanOut` 扩张 grain。
4. **实体清单**：`prepare_root` 的第一个实体列表由 `ont.collect_entity(T)` 显式
   给出，不依赖全局扫描。
5. **授权函数**：`Fn(ont.Subject, Type) -> Bool`；`Subject = {tenant, role}`。
6. **请求**：`QueryRequest` 只表达"要什么"：
   - `measures`/`dimensions` 各是 `Request = {id: capability TypeId, subject,
     input: Value}` 的数组，保持原始顺序；
   - `filters` 是有序有类型维度筛选（`FilterRequest = {id, subject, op, input}`，
     `op` 取 `'Eq/'Ne/'Gt/'Ge/'Lt/'Le`），引用封闭 DimensionId，输入是领域输入
     （由企业知识转换为 QB `Val`）；**只有显式声明筛选能力（kind）的维度才可
     筛选**；
   - `ordering` 是 `OrderRequest = {target: OrderTarget, direction: 'Asc/'Desc}`，
     其中 `OrderTarget = enum { 'Measure(Type), 'Dimension(Type) }` 显式区分
     类别，目标必须是本次请求已请求的 measure/dimension；
   - `limit` 是可选正整数（Top N）；
   - 请求不得携带领域表达式、mapping、Plan 节点或 SQL。

decorator 的 `aggAtom`/`opAtom`/`kindAtom`/`fnAtom` 使用 Atom 字面量，在装饰期
转换为封闭枚举：`'Count 'Sum 'Avg 'Min 'Max`；`'Eq 'Ne 'Gt 'Ge 'Lt 'Le`；
`'IntKind 'FloatKind 'StringKind 'BoolKind`；`'Substr 'Lower 'Upper 'Length
'Trim 'Abs 'Round 'Floor 'Ceil`；未知 Atom 在装配期失败。

## lowering 保证（prepare_root 之后，每次 lower 调用）

对一次 `QueryRequest`，`prepared.lower(req)` 依次执行并保证：

1. **独立解析并授权每项能力**：按请求顺序解析 measure/dimension；未知能力、
   未授权（authorize 返回 False）立即 `fail!`。
2. **输入校验**：无 filter 的 measure 输入必须为 `'None`；有 filter 的 measure
   输入必须匹配声明种类；dimension 不接受输入。不匹配立即 `fail!`。
3. **grain 兼容**：所有 measure 必须位于同一基点实体（一次请求由 measure 决定
   base grain）；否则 `fail!("measure grain conflict", req)`。
4. **推导维度实体并选择安全关系**：维度实体等于基点时无需路径；否则从
   `base_paths`（BFS：最短边数优先，同长度按关系目录索引序列字典序最小，深度
   上限 8，有向环稳定）选择安全路径。**反向 fan-out 派生**：preparation 会从
   每条 safe child -> parent FK 边自动派生反向 parent -> child fan-out 边，派生边
   只进入 reachability 分类（`reach`），绝不进入 `base_paths`/safe path 或最终
   join。只经 fan-out（含派生边）可达的目标拒绝
   （`fail!("dimension target only reachable via fan-out relation", ...)`），
   不可达目标拒绝（`fail!("dimension target entity is missing", ...)`）。
5. **组装覆盖所有请求且没有额外请求的标准 Plan**：每个成功请求恰有一个投影
   （measures 按请求顺序在前，dimensions 按请求顺序在后）；group_by 恰好是全部
   维度表达式；关系按维度请求顺序展开为 `Inner` join，共享边只保留首次出现；
   filter 为全部筛选条件（`And` 合并）的全局人口过滤，字面量与过滤值全部绑定化。
6. **有类型维度筛选**：`filters` 按请求顺序解析并授权；未知维度、**未声明筛选
   能力（kind = None）**、输入种类不匹配、目标不安全/缺失都原子失败。筛选
   维度可以不在 projections/group_by 中，但其实体路径仍并入 join（与投影维度
   共享边去重）。多个筛选按请求顺序以 `And` 组合，值进入 bindings；computed
   维度筛选复用其规范表达式（内部字面量同样绑定化）。
7. **排序**：`ordering` 的目标以 `OrderTarget` 标签（`'Measure`/`'Dimension`）
   在对应已请求集合中解析；eDSL 只从已解析的规范表达式（聚合调用或维度表达式）
   构造 `qb.OrderItem`，保持请求顺序（支持"指标降序 + 维度升序"稳定 tie-break）；
   引用未请求目标按类别原子失败。
8. **Top N**：`limit` 为可选正整数；非正整数原子失败；成功时写入 `Plan.limit`，
   由 QueryBuilder 生成 `LIMIT ?` 并把 N 放入 bindings。
9. **profile 验证**：Plan 组装完成后调用 `qb.validate(plan, profile)`；越界立即
   `fail!("plan is out of profile", req, issue)`，不发布部分 Plan。

成功时返回 `qb.Plan`；`plan.revision` 与 `revision` 原样一致。

## 公共类型

```telora
type Subject = struct { tenant: String, role: String };
type Request = struct { id: Type, subject: Subject, input: Value };
type OrderDirection = enum { 'Asc, 'Desc };
type OrderTarget = enum { 'Measure(Type), 'Dimension(Type) };
type FilterRequest = struct { id: Type, subject: Subject, op: FilterOp, input: Value };
type OrderRequest = struct { target: OrderTarget, direction: OrderDirection };
type QueryRequest = struct {
    measures: Array(Request),
    dimensions: Array(Request),
    filters: Array(FilterRequest),
    ordering: Array(OrderRequest),
    limit: Option(Int),
};

type EntityFacts = struct { ty: Type, table: String, alias: String,
    fields: Array(FieldFacts), entity_measures: Array(EntityMeasureItem) };
type FieldFacts = struct { index: Int, name: String, column: Option(String),
    is_key: Bool, measures: Array(FieldMeasureItem), dims: Array(DimensionItem),
    computed: Array(ComputedDimensionItem), relation: Option(RelationItem) };

type MeasureDesc = struct { id: Type, alias: String, entity: Type, agg: AggKind,
    field: Option(Int), filter: Option(FilterSpec) };
type DimensionDesc = struct { id: Type, alias: String, entity: Type,
    field: Option(Int), computed: Option(ComputedSpec), kind: Option(ValKind) };
type RelationDesc = struct { index: Int, from: Type, via_field: Int,
    target: Type, kind: RelationKind };
type Path = struct { target: Type, edges: Array(Int) };
type BasePaths = struct { base: Type, paths: Array(Path) };
type ReachInfo = struct { base: Type, entities: Array(Type) };

type PreparedKnowledge = struct {
    revision: String,
    profile: qb.PlanProfile,
    entities: Array(EntityFacts),
    measures: Array(MeasureDesc),
    dimensions: Array(DimensionDesc),
    relations: Array(RelationDesc),   # 作者声明的关系（SSOT），不含派生边
    base_paths: Array(BasePaths),     # 仅安全边；不含派生 fan-out 边
    reach: Array(ReachInfo),          # 安全 + fan-out（含派生反向边）并集
    lower: Fn(QueryRequest) -> qb.Plan,
};
```

`relations` 是作者声明的 nominal relation（SSOT）。`reach` 的可达性基于
`relations` 与 `add_derived_fanout(relations)` 的并集：每条 safe child -> parent
FK 边派生反向 parent -> child fan-out 边，用于把目标归类为 safe / fan-out-only /
missing；派生边不进入 `base_paths`、safe path 或最终 join。

## 公共函数

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| `collect_entity` | `for(E) Fn(TypeOf(E)) -> EntityFacts` | 读取实体 typed properties |
| `prepare_root` | `Fn(String, qb.PlanProfile, Array(EntityFacts), Fn(Subject, Type) -> Bool) -> PreparedKnowledge` | 装配并发布 prepared payload |
| `select_paths` | `Fn(Array(RelationDesc), Type) -> Array(Path)` | 仅安全边的 BFS 路径 |
| `reach_entities` | `Fn(Array(RelationDesc), Type) -> Array(Type)` | 安全 + fan-out 并集可达性 |
| `add_derived_fanout` | `Fn(Array(RelationDesc)) -> Array(RelationDesc)` | 从 safe FK 边派生反向 fan-out 边（仅用于 reachability） |
| `find_entity` / `find_measure` / `find_dimension` | 按 TypeId 查找 | 索引查询 |
| `field_facts` / `field_column` / `entity_key` | 字段/列/key 查询 | 索引查询 |
| `find_path` / `is_reachable` / `find_base_paths` | 路径/可达性查询 | 索引查询 |
| decorators | `column, key, source, measure, measure_filtered, entity_measure, dimension, dimension_typed, computed_dimension, computed_dimension_typed, relation` | typed property 工厂 |
| `resolve_filter` / `filter_expr` | 维度筛选解析 / 表达式构造 | lowering 内部 |
| `resolve_ordering` / `direction_to_qb` | 排序解析 | lowering 内部 |
| `resolve_limit` | Top N 校验 | lowering 内部 |
| `measure_expr` | measure 规范表达式（聚合调用） | lowering 内部 |
| `is_scalar_value` | 标量 Value 判断 | lowering 内部 |

## 语义保证

1. **事实就地表达**：物理列、key、measure、dimension、relation 都是 typed
   property；不建立 EntityId/AttributeId/String 连接的平行事实目录。实体与能力
   身份都是 nominal TypeId。
2. **一次性准备**：`prepare_root` 读取 metadata、建立索引、验证关系图、预计算
   安全路径；`lower` 热路径只消费 prepared payload，不重新扫描 metadata、不重新
   构图、不执行 BFS。
3. **确定性**：同一请求重复 lowering 得到逐字节相同的 Plan（`verify.telora`
   断言 `p1 == p2` 且 `transform_sqlite` 输出一致）。
4. **失败原子性**：任何失败都通过 `fail!` 携带原始 subject 与能力 id 报告，
   不发布部分 Plan；公共 API 不返回 Rejection/诊断数组/逐请求 Evidence。
5. **无预渲染 SQL**：受控表达式（`Substr(attribute, 1, 7)` 等）与过滤值的字面量
   全部进入 `Query.bindings`，SQL 文本只出现 `?` 占位符。
6. **类型边界**：公共 API 不使用 `Any`/`Dyn`/native 声明；`Plan.revision` 原样
   保留。
7. **profile 只收窄不改变语义**：`prepare_root` 收到的 profile 决定接受哪些
   算子；`lower` 产出的 Plan 必须通过 `qb.validate`。

## 边界与限制

- 一次请求必须包含至少一个 measure；所有 measure 必须共享同一基点实体（grain
  兼容由 eDSL 拒绝，不跨 grain 组装）。
- fan-out 关系（作者声明的或从 safe FK 边派生的反向边）只能进入可达性分类；
  维度目标（含筛选维度）只经 fan-out 可达时拒绝发布，不产生任何 join/Plan/Query。
- 关系路径最大深度为 8（BFS 在 8 层后停止；未访问后继不再扩展）。
- measure 过滤与维度筛选都是查询级人口过滤：全部条件以 `And` 合并为全局
  WHERE；需要不同人群的指标应拆分为不同请求。
- 只有显式声明筛选能力（kind）的维度可进入 filters；普通 `dimension`/
  `computed_dimension`（kind = None）筛选会以
  `dimension has no filter capability` 原子失败。
- 排序目标必须是已请求的 measure/dimension，并以 `OrderTarget` 标签显式区分；
  排序不引入新的 join（排序表达式只来自已解析能力）。
- `limit` 必须是正整数（`'Some(0)`/负数原子失败）；`'None` 表示无限制。
- 维度/指标 id 的渲染别名必须是合法 SQL 标识符（`[A-Za-z_][A-Za-z0-9_]*`），
  由 `qb.ident` 在装配期校验。
- 请求输入是 `std/value.Value`；`'Bytes`/`'Array`/`'Object` 等种类不能作为过滤
  值（`value_to_val`/`is_scalar_value` 拒绝）。
- 公共边界不携带 Bytes；稳定 JSON codec/schema 请排除 Bytes 字段。
