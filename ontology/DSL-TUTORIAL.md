# EnterpriseKnowledge eDSL 教程（A3 可独立使用）

本教程说明如何用 ontology eDSL 表达企业知识并把它一次性编译为
`prepared Fn(Request) -> Plan`。阅读本文不需要阅读任何源码；示例位于
`ontology/src/sample.telora`（虚构产品目录知识）。

本 eDSL 不定义自己的 Plan/PlanProfile/Query：它们全部来自 QueryBuilder 公共
交付。Plan 只能使用 QueryBuilder 的标准算子构造，并通过其 profile 验证。

阅读本文后，你应该能够：

1. 用 nominal entity types + typed properties 声明企业知识；
2. 声明 measure/dimension/filter capability 与安全关系；
3. 通过 root provider 一次性 prepare 并发布 KnowledgePayload；
4. 构造 QueryRequest（有类型维度筛选、有序排序、可选正整数 Top N）；
5. 调用 prepared lowering 得到 Plan，并把它具体化为参数化 SQLite Query。

## 0. 导入边界

```telora
import "@src/lib.telora" as edsl;        # 本 eDSL 核心（领域无关）
import "query-builder/lib.telora" as qb; # QueryBuilder 公共入口
```

## 1. 声明实体

实体是具名 Struct，用 `@edsl.table(name, alias)` 声明物理表，用
`@edsl.column("col")` 声明 member 的物理列。未声明 `@edsl.column` 的 member
默认以 member 名作为列名。

```telora
@edsl.table("products", "p")
type Products = struct {
    @edsl.column("id")
    id: Int,
    @edsl.column("sku")
    sku: String,
    @edsl.column("name")
    name: String,
    @edsl.column("price")
    price: Float,
};
```

注意：computed 表达式按 **canonical member index** 引用同一实体的成员，该索引是
`type_desc.fields(Entity)` 返回的顺序（当前实现按成员名排序），不是源码声明顺序。

## 2. 声明能力（member typed properties）

能力声明用具名 decorator 函数（枚举/记录参数在 decorator 位置不做 singleton
拓宽，因此先命名再应用）：

```telora
def measure_total_value: Fn(FieldPropertyCtx, Option(edsl.MeasureProperty)) -> edsl.MeasureProperty =
    edsl.measure("total_value", 'Sum, 'False, 'True);
#                                        ^id       ^agg   ^distinct ^authorized
def dimension_product_name: Fn(FieldPropertyCtx, Option(edsl.DimensionProperty)) -> edsl.DimensionProperty =
    edsl.dimension("product_name", 'True, 'Text, 'True);
#                                  ^filterable ^value_kind ^authorized
def computed_name_length: Fn(FieldPropertyCtx, Option(edsl.ComputedProperty)) -> edsl.ComputedProperty =
    edsl.computed("name_length", 'Length, ['Member(2)]);
#                 ^关联 dimension ^func   ^参数：Member(i)/Literal(val)

type Products = struct {
    @measure_total_value
    @edsl.column("price")
    price: Float,
    @computed_name_length
    @dimension_name_length
    @edsl.column("name")
    name: String,
};
```

- `measure(id, aggregate, distinct, authorized)`：成员成为指标，在其 natural
  grain（所在实体）上登记。
- `dimension(id, filterable, value_kind, authorized)`：成员成为维度。
  `value_kind` 为 `'Text / 'Number / 'Flag`。筛选值规则：
  - `'Text` 与 `'Number` 都支持 `'Eq / 'Ge / 'Le`（Text 沿用 String 字典序）；
  - `'Flag` 只允许 `'Eq`；
  - 值类型必须匹配：Text 维度用 String 值、Number 维度用 Int/Float 值、
    Flag 维度用 Bool 值，不能把 Text 伪装成 Number。
- `computed(dimension_id, func, args)`：为指定 dimension 提供规范计算表达式，
  参数 `'Member(i)` 引用同实体成员（canonical index），`'Literal(v)` 是绑定值
  字面量。筛选/分组/排序都复用同一表达式。
- 同一成员可以声明多个同类型 decorator：它们按源码顺序 **fold** 合并为一个
  property（例如一个成员上的多个 measure，或一个类型上的多个 relation）。

## 3. 声明关系（type typed properties）

关系在源实体类型上声明，`to` 用实体 Type 值引用，并带结构化等值 mapping：

```telora
def categories_ty: Type = type_desc.children(TypeOf(Categories))[0];

def products_to_categories: Fn(Type, Option(edsl.RelationProperty)) -> edsl.RelationProperty =
    edsl.relation(categories_ty, 'Safe, 'Inner, "category_id", "id");
#                                ^kind ^join_kind ^from_column      ^to_column

@products_to_categories
@edsl.table("products", "p")
type Products = struct { ... };
```

`RelationKind` 区分 `'Safe`（grain-safe）与 `'FanOut`（会扩张 grain）。prepare
阶段一次性计算安全路径：最短边数优先，同长度按目录索引序列字典序最小，最大深度
8。fan-out-only 目标可被分类但不会进入 Plan。

## 4. 声明 root 并一次性 prepare

root 是显式列出全部实体类型的 Struct，用 `@edsl.knowledge(revision, profile)`
装饰。profile 是本知识接受的 QueryBuilder `PlanProfile`。

```telora
def sample_profile: qb.PlanProfile = {
    allow_filter: 'True,
    allow_join: 'True,
    join_kinds: ['Inner],
    allow_aggregation: 'True,
    aggregate_functions: ['Count, 'Sum, 'Avg],
    allow_distinct: 'False,
    allow_group_by: 'True,
    allow_order_by: 'True,
    allow_limit: 'True,
    scalar_functions: ['Substr, 'Length],
};

@edsl.knowledge("catalog-1", sample_profile)
type KnowledgeRoot = struct {
    products: Products,
    categories: Categories,
    regions: Regions,
};
```

prepare 只运行一次（tool stage）：读取 property、验证关系图与能力、构建索引、
计算安全路径、准备 closures，然后发布 `KnowledgePayload`。hot path 不再枚举
metadata、重建关系图或执行 BFS。

## 5. 发布行为与跨模块复用

```telora
def payload: edsl.KnowledgePayload =
    property.evidence@[edsl.KnowledgePayload, KnowledgeRoot](KnowledgeRoot, edsl.KnowledgePayload);

def lower_sample: Fn(edsl.QueryRequest) -> qb.Plan = fn(req) {
    edsl.lower_with(payload, req)
};
```

`payload` 与 `lower_sample` 是已发布行为：其他模块（如 main/verify）导入本模块
后复用同一份 payload 与 lowering，行为一致。

## 6. 构造 QueryRequest

`QueryRequest` 直接表达独立的有类型维度筛选、有序排序和可选正整数 Top N：

```telora
let req: edsl.QueryRequest = {
    measures: [
        {id: "product_count", subject: "analyst", input: {weight: 1.0}},
    ],
    dimensions: [
        {id: "category_label", subject: "analyst", input: {hint: "group"}},
    ],
    filters: [
        {id: "product_name", subject: "analyst", op: 'Eq, input: 'String("widget")},
        {id: "name_length", subject: "analyst", op: 'Ge, input: 'Int(3)},
    ],
    ordering: [
        {target: 'Measure("total_value"), direction: 'Desc},
        {target: 'Dimension("category_label"), direction: 'Asc},
    ],
    limit: 'Some(5),
};
```

- `filters`：有序；`op` 为 `'Eq / 'Ge / 'Le`；`input` 是 `qb.Val`，全部参数化。
  Text 与 Number 维度支持 `Eq/Ge/Le`，Flag 维度只支持 `Eq`；值类型必须与维度
  value_kind 匹配。
- `ordering`：只能引用本请求已经选择的投影，`'Measure(id)` / `'Dimension(id)`
  用封闭变体区分，方向 `'Asc / 'Desc`。
- `limit`：可选正整数（Top N）。

## 7. Lowering 与端到端 Query

```telora
let plan = lower_sample(req);                       # Fn(Request) -> Plan（含 profile 验证）
let query = qb.build_query(sample_profile, plan);   # QueryBuilder 公共 SQLite 具体化
```

`lower_with` 按顺序：解析并授权每项能力 → 校验 measure grain 兼容 → 推导维度
所需实体并选择安全关系 → 组装覆盖所有请求的标准 Plan（含筛选安全路径、稳定排序、
Top N）→ 调用 `qb.validate(plan_profile, plan)`。失败通过 `fail!` 原子失败，
不发布部分 Plan。

## 8. 验证命令

```text
./bin/telora run main -C ontology                          # 端到端：Request -> Plan -> Query
./bin/telora run verify -C ontology                        # property fold/覆盖/关系/筛选/排序/Top N/bindings/profile/确定性/跨模块
./bin/telora run invalid -C ontology --best-effort         # 非法请求：诊断且无 Plan/Query
./bin/telora check @test/ontology.telora -C ontology       # 公共契约检查
./bin/telora query exports @bin/main.telora -C ontology    # 入口接口
```
