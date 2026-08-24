# EnterpriseKnowledge eDSL 教程

本文面向第一次使用本 eDSL 的企业知识作者。本 eDSL 让你以 Telora 的 nominal
entity types 与 typed properties 表达企业知识，并把 metadata 一次性编译为
prepared `Fn(QueryRequest) -> qb.Plan`；随后可以调用公共 QueryBuilder
（`query-builder`）得到确定性的 SQLite Query。

先读 [`../docs/TELORA.md`](../docs/TELORA.md) 了解 Telora 语言基础。所有示例都
可以在 `ontology/` crate 内直接运行。

## 1. 概念总览

```text
实体类型 + typed properties（物理列、key、measure、dimension、relation、source）
  -> collect_entity(...) 显式实体清单
  -> prepare_root(...) 一次性验证并建立索引/安全路径
  -> prepared.lower(QueryRequest) -> qb.Plan
  -> qb.validate / qb.transform_sqlite -> Query
```

关键约束：

- 实体是具名 Struct；能力（measure/dimension）是具名 capability Type；一切身份
  都是 nominal TypeId，不使用 String/Atom 平行目录。
- 物理列、key、relation、measure、dimension 等局部事实用 typed property 就近写
  在实体字段/类型上。
- 实体清单由知识作者显式给出（`collect_entity`），不依赖全局扫描。
- 每次 lowering 只消费 prepared payload（索引与路径），不重新扫描 metadata。

## 2. 最小知识

### 2.1 声明能力 TypeId

能力（measure 与 dimension）先声明为空 struct，作为名义身份：

```telora
type SessionCount = struct {};
type Track = struct {};
```

### 2.2 声明实体

```telora
import "@src/ontology.telora" as ont;

@ont.source("conference_sessions", "s")
@ont.entity_measure(SessionCount, "SessionCount", 'Count)
type Session = struct {
    @ont.column("session_id") @ont.key
    id: Int,
    @ont.column("track") @ont.dimension(Track, "Track")
    track: String,
};
```

- `@ont.source("物理表名", "别名")`：实体到基础数据源的映射。
- `@ont.column("物理列名")`：字段到物理列的映射。
- `@ont.key`：标记实体 key 字段（join 的右端）。
- `@ont.dimension(CapType, "渲染别名")`：字段级属性维度。
- `@ont.dimension_typed(CapType, "渲染别名", 'StringKind)`：带类型筛选输入的维度
  （filter 输入必须匹配声明的 `'IntKind/'FloatKind/'StringKind/'BoolKind`）。
- `@ont.entity_measure(CapType, "渲染别名", 'Count)`：类型级指标（COUNT(*)）。
- `@ont.measure(CapType, "渲染别名", 'Sum)`：字段级指标。
- `@ont.measure_filtered(CapType, "渲染别名", 'Count, 'Gt, 'IntKind)`：带受控
  过滤输入的指标（输入 Value 必须是 'Int）。
- `@ont.computed_dimension(CapType, "渲染别名", 'Substr, [1, 7])`：受控计算维度；
  字面量参数在 lowering 时进入 bindings，不进入 SQL 文本。
- `@ont.computed_dimension_typed(CapType, "渲染别名", 'Substr, [1, 7], 'StringKind)`：
  带类型筛选输入的 computed 维度；筛选复用该 computed 规范表达式（不退回原始
  列、不复制 capability）。
- `@ont.relation(TargetType, 'Safe)`：字段级关系（本字段是到目标实体 key 的
  外键）；`'Safe` 保持 grain，`'FanOut` 会扩张 grain（不可用于安全路径）。

同一字段/类型上的多个同类型 decorator 按源码顺序 fold 合并。

### 关系方向与反向 fan-out

`@ont.relation(Target, 'Safe)` 挂在持有外键的字段上，物理方向是 child -> parent
（例如 `Feedback.session_id -> Session.id` 是 safe 的 child->parent FK 边）。
preparation 会自动从每条 safe FK 边派生反向 `parent -> child` 的 fan-out 边
（`Session -> Feedback`），该派生边**只用于可达性分类**：

- 它不会进入 safe path，也不会生成任何 join；
- 从 Session 基点出发，`Session -> Feedback -> Response -> Rating` 这类链会被
  识别为"只经 fan-out 可达"；请求其上的维度（如 `RatingScore`）会以
  `dimension target only reachable via fan-out relation` 失败，不发布部分
  Plan/Query。

示例见 `ontology/src/example.telora` 中的 `Feedback`/`Response`/`Rating` 链。

### 2.3 授权

```telora
def authorize: Fn(ont.Subject, Type) -> Bool = fn(subject, id) {
    if subject.role == "admin" { 'True } else { 'False }
};
```

### 2.4 装配

```telora
import "query-builder/lib.telora" as qb;

export def prepared: ont.PreparedKnowledge =
    ont.prepare_root("conference-ontology-v1", qb.standard_profile, [
        ont.collect_entity(Session),
    ], authorize);
```

`prepare_root(revision, profile, entities, authorize)` 在装配期验证关系图、能力 id
唯一性，预计算每个实体作为基点的安全路径与可达性，并发布包含 lowering closure 的
`PreparedKnowledge`。

## 3. 请求、筛选、排序与 Top N

```telora
def req: ont.QueryRequest = {
    measures: [{id: SessionCount, subject: {tenant: "acme", role: "admin"}, input: 'None}],
    dimensions: [{id: Track, subject: {tenant: "acme", role: "admin"}, input: 'None}],
    filters: [
        {id: Track, subject: {tenant: "acme", role: "admin"}, op: 'Eq, input: 'String("AI")},
        {id: CreatedMonth, subject: {tenant: "acme", role: "admin"}, op: 'Ge, input: 'String("2026-04")},
        {id: CreatedMonth, subject: {tenant: "acme", role: "admin"}, op: 'Le, input: 'String("2026-06")},
    ],
    ordering: [
        {target: 'Measure(TotalCapacity), direction: 'Desc},
        {target: 'Dimension(Track), direction: 'Asc},
    ],
    limit: 'Some(5),
};

def plan: qb.Plan = prepared.lower(req);
def query: qb.Query = qb.transform_sqlite(plan, prepared.profile);
```

- 请求项只表达"要什么"：`id` 是能力 TypeId，`subject` 是提交者，`input` 是
  有类型输入（`std/value.Value`）。
- measure 的 `input`：未声明 filter 时必须为 `'None`；声明了 filter 时必须是
  声明种类对应的 Value（如 `'Int(60)`）。
- dimension 的 `input` 必须为 `'None`。
- `filters`：有类型维度筛选，按请求顺序以 `And` 组合；`op` 取 `'Eq/'Ge/'Le`
  （也可用 `'Ne/'Gt/'Lt`）；`input` 是领域输入，由企业知识转换为 QB `Val`
  （查询方不能提交 Expr/列/表/SQL）。**只有显式声明筛选能力（kind）的维度
  （`dimension_typed` / `computed_dimension_typed`）才可筛选**；未声明筛选能力
  的维度（普通 `dimension` / `computed_dimension`）进入 filters 会原子失败
  （`dimension has no filter capability`）。筛选维度可以不出现在
  projections/group_by 中，但其实体路径仍会并入 join；同一维度可有多个筛选
  （范围）。computed 维度的筛选复用其规范表达式（如 `substr(created_at, ?, ?)
  >= ?`），内部字面量与筛选值都进入 bindings。
- `ordering`：目标必须是本次请求已请求的 measure/dimension，用封闭
  `OrderTarget = enum { 'Measure(Type), 'Dimension(Type) }` 显式区分类别，
  `Asc/Desc`；eDSL 只从已解析的规范表达式构造 `OrderItem`；引用未请求目标
  （按类别）原子失败。
- `limit`：可选正整数；非正整数原子失败，成功时写入 `Plan.limit` 并绑定化。
- lowering 失败（未知能力、未授权、grain 冲突、目标缺失/不安全、筛选/排序/
  limit 不合法、profile 越界）一律通过 `fail!` 携带原始 subject 报告，不发布
  部分 Plan。

## 4. 运行命令

```bash
./bin/telora run main -C ontology          # 成功示例（含筛选/排序/Top N）
./bin/telora run verify -C ontology        # 验证套件（17 项断言）
./bin/telora run invalid -C ontology --best-effort   # 非法请求失败诊断（16 类）
./bin/telora check @test/ontology.telora -C ontology # 契约检查
./bin/telora query exports @bin/main.telora -C ontology
```

## 5. 完整示例

见 `ontology/src/example.telora`（实体与装配）与 `ontology/src/bin/main.telora`
（请求 -> Plan -> Query）。虚构领域为 conference analytics，不含任何物流题面
实体、表、列或公式。
