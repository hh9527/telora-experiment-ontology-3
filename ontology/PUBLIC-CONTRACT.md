# EnterpriseKnowledge eDSL 公共契约

本文档描述 `ontology/src/lib.telora` 的稳定公共边界：企业作者输入
EnterpriseKnowledge 的方式、prepared lowering 的保证，以及与 QueryBuilder
公共交付的边界。内部模块布局、图算法与索引实现不是本契约的一部分。

Plan、PlanProfile、Query 与算子 vocabulary 全部由 QueryBuilder 公共交付
（`query-builder/lib.telora`）；本 eDSL 不另行定义 Plan，不负责 `Plan -> Query`
（SQLite 具体化只是示例展示），也不包含任何企业领域事实。

## 1. 目标与边界

- 领域无关：eDSL 核心不包含任何企业实体、表、列、指标、维度或关系事实。
- 输入用 nominal entity types + typed properties 就近表达；物理列、key、
  关系与能力使用 type/member typed property，不建立按 EntityId/AttributeId/
  String 连接的平行事实目录。
- 公共边界不使用 `Any`/`Dyn`/native 擦除；不接收预渲染 SQL、最终 Plan builder
  或 String 反查领域数据。
- 每次业务 lowering 只消费 prepared payload 的规范索引、路径与 closure；
  不重新枚举完整 metadata、不重建关系图、不执行 BFS。

## 2. 公共类型

### 业务 vocabulary（交换协议）

```telora
type MeasureId = String;
type DimensionId = String;
type Subject = String;
type FilterOp = enum { 'Eq, 'Ge, 'Le };
type OrderDirection = enum { 'Asc, 'Desc };
type RelationKind = enum { 'Safe, 'FanOut };
type ValueKind = enum { 'Text, 'Number, 'Flag };
```

### Request（企业作者提交的有类型意图）

```telora
type MeasureInput = struct { weight: Float };
type DimensionInput = struct { hint: String };
type FilterInput = qb.Val;   # 筛选值一律参数化进入 bindings

type MeasureRequest = struct { id: MeasureId, subject: Subject, input: MeasureInput };
type DimensionRequest = struct { id: DimensionId, subject: Subject, input: DimensionInput };
type FilterRequest = struct { id: DimensionId, subject: Subject, op: FilterOp, input: FilterInput };
type OrderTarget = enum { 'Measure(MeasureId), 'Dimension(DimensionId) };
type OrderRequest = struct { target: OrderTarget, direction: OrderDirection };
type QueryRequest = struct {
    measures: Array(MeasureRequest),
    dimensions: Array(DimensionRequest),
    filters: Array(FilterRequest),
    ordering: Array(OrderRequest),
    limit: Option(Int),
};
```

约定：

- `filters` 有序；筛选维度不必同时投影，但仍须授权并选择 grain-safe 路径；
  多个筛选按请求顺序用标准 `And` 组合。
- 筛选值规则：`'Text` 与 `'Number` 维度都支持 `'Eq / 'Ge / 'Le`（Text 沿用
  String 字典序）；`'Flag` 维度只支持 `'Eq`。值类型必须与 `value_kind` 匹配：
  Text 维度只能使用 `'String` 值、Number 维度只能使用 `'Int / 'Float` 值、
  Flag 维度只能使用 `'Bool` 值；不能把 Text 伪装成 Number。
- `ordering` 只能以 `'Measure(id)` / `'Dimension(id)` 引用本请求已经选择的
  投影（封闭变体区分类别），方向 `'Asc / 'Desc`；不接受任意表达式。
- `limit` 是可选正整数（Top N）；非正整数必须失败。
- 筛选值、limit 与 computed 字面量都由 QueryBuilder 参数化，绝不写入 SQL 文本。

### Property carriers（企业作者词汇表）

```telora
@property('Type)  type TableProperty = struct { name: String, alias: String };
@property('Field)  type ColumnProperty = struct { column: String };
@property('Field)  type MeasureProperty = struct { measures: Array(MeasureInfo) };
@property('Field)  type DimensionProperty = struct { dimensions: Array(DimensionInfo) };
@property('Field)  type ComputedProperty = struct { exprs: Array(ComputedExpr) };
@property('Type)   type RelationProperty = struct { relations: Array(RelationInfo) };
```

同一 carrier 的多个 decorator 按源码顺序 fold 合并（同一成员可声明多个
measure/dimension/computed；同一实体类型可声明多个 relation）。

### Prepared payload

```telora
type KnowledgePayload = struct {
    revision: String,
    entities: Array(EntityEntry),      # { index, ty, table, columns }
    measures: Array(MeasureEntry),     # { id, entity, member, column, aggregate, distinct, authorized }
    dimensions: Array(DimensionEntry), # { id, entity, member, column, computed, filterable, value_kind, authorized }
    relations: Array(RelationEntry),   # { from, to, kind, join_kind, from_column, to_column }
    paths: Array(FromPaths),           # 预计算安全路径（from -> [{to, edges, fan_out_only}]）
    profile_config: ProfileConfig,     # Bool + 枚举名 String（重建 qb.PlanProfile）
    measure_expr: Fn(Int) -> qb.SelectExpr,
    dimension_expr: Fn(Int) -> qb.ValueExpr,
};
```

## 3. 公共能力

```telora
table / column / measure / dimension / computed / relation   # decorator builder
knowledge: Fn(String, qb.PlanProfile) -> Fn(Type, Option(KnowledgePayload)) -> KnowledgePayload
lower_with: Fn(KnowledgePayload, QueryRequest) -> qb.Plan
profile_to_config / config_to_profile                         # profile 原始数据往返
find_measure / find_dimension / find_path / check_filter_value / member_column
```

- `knowledge(revision, profile)` 是 root provider：显式读取 root 字段列出的实体，
  收集 property、验证关系图与能力、构建索引、准备安全路径与 closures，发布
  `KnowledgePayload`；任何验证失败（缺表、关系目标未列出、重复 id）都会使发布
  原子失败。
- `lower_with(payload, req)` 是 prepared lowering，按 DESIGN.md 六步执行并以
  `qb.validate` 结束；成功返回 Plan，失败通过 `fail!` 原子失败且不发布部分 Plan。

## 4. Lowering 保证

对合法 Request：

1. 独立解析并授权每项 measure/dimension/filter 能力，校验有类型输入；
2. 校验所有 measure 的 grain（实体）兼容；base grain 由 measures 决定；
3. 推导维度所需实体并选择安全关系（路径覆盖投影与筛选需求）；
4. 组装覆盖所有请求且没有额外请求的标准 Plan：每个请求恰有一个对应投影，
   与维度一致的 grouping、有序 filter、稳定排序、Top N；
5. 排序表达式只从已解析的投影构造；
6. 调用 QueryBuilder 的 profile 验证后才发布 Plan。

失败类别（eDSL 侧诊断）：

| 场景 | 诊断 |
| --- | --- |
| 未知 measure/dimension | `unknown measure` / `unknown dimension` |
| 未授权能力 | `unauthorized measure` / `unauthorized dimension` |
| 非法能力输入 | `invalid measure input` / `invalid dimension input` |
| 缺失筛选能力 | `missing filter capability` |
| 非法筛选值 | `invalid filter value` / `invalid filter value for range comparison`（含 Flag 范围比较、Text/Number 类型不匹配） |
| 未请求排序目标 | `unrequested ordering target` |
| 非正整数 limit | `limit must be a positive integer` |
| measure grain 冲突 | `measure grain conflict` |
| 维度/筛选不可达或仅 fan-out | `dimension not safely reachable` / `filter dimension not safely reachable` |

QueryBuilder 侧结构/profile 失败保留其 `structure:` / `profile:` 前缀。

## 5. 与 QueryBuilder 的边界

- eDSL 只消费 QueryBuilder 公共教程与契约；Plan 组装只使用标准算子。
- `qb.transform_sqlite` / `qb.build_query` 不是 eDSL API；示例（`main`）用它展示
  端到端 Query，且不会把 SQLite 细节写回方言中立 Plan 的语义。
- 本知识接受的 `PlanProfile` 在 prepare 时以原始数据（Bool + 枚举名）存入
  payload，lowering 时重建全新 `qb.PlanProfile` 再调用 `qb.validate`；这是为了
  避开属性发布对枚举数组元素名义身份的破坏（见 NOTES.md 限制 L1）。

## 6. 验证命令

```text
./bin/telora run main -C ontology
./bin/telora run verify -C ontology
./bin/telora run invalid -C ontology --best-effort
./bin/telora check @test/ontology.telora -C ontology
./bin/telora query exports @bin/main.telora -C ontology
```
