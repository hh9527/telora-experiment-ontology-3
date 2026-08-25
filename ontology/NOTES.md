# NOTES：设计、验证结果与限制

## 1. 设计概览

`ontology/src/lib.telora` 提供领域无关的 EnterpriseKnowledge eDSL：

- 企业作者用 nominal entity types + typed properties 表达知识；能力（measure/
  dimension/filter）、物理列与关系都就近挂在 member/type property 上，没有平行
  的 EntityId/AttributeId/String 事实目录。
- `@knowledge(revision, profile)` root provider 一次性读取 root 字段显式列出的
  实体类型，收集 property、验证关系图与能力、构建索引、计算安全路径、准备
  closures，发布 `KnowledgePayload`（property 形式，跨模块经 evidence 复用）。
- `lower_with(payload, req)` 是 hot path：只消费 payload 的规范索引、路径与
  closures，从不重新枚举 metadata、重建关系图或执行 BFS。
- Plan/PlanProfile/Query 全部来自 QueryBuilder 公共交付；lowering 末尾调用
  `qb.validate` 后才发布 Plan。

## 2. 关键实现决策

- **Request 具体类型**：`MeasureId`/`DimensionId`/`Subject` 用 String 作为封闭
  业务 vocabulary（交换协议）；`FilterInput = qb.Val` 使筛选值天然参数化。
  排序目标用封闭 `OrderTarget = 'Measure(id) | 'Dimension(id)` 变体区分，不用
  裸 Type 加查找顺序推断类别。
- **computed dimension**：表达式与 dimension 绑定（`ComputedProperty.exprs` 中
  的 `dimension_id`），筛选/分组/排序复用同一规范表达式；字面量 `'Literal(v)`
  一律 lower 为绑定值。
- **property fold**：同一 carrier 的多个 decorator 按源码顺序合并（relation
  折叠为关系数组、member 折叠为能力数组），并在 verify 中验证。
- **安全路径**：prepare 阶段对每个实体做 BFS（safe 边，最短边数优先，同长度
  按目录索引序列字典序最小，最大深度 8），并计算 union 可达性分类
  （safe / fan-out-only / missing）。lowering 只查表。
- **canonical member index**：`type_desc.fields` 返回的顺序（当前实现按成员名
  排序）是 member 的内部身份；computed 表达式用该索引引用同实体成员。

## 3. 验证结果

```text
./bin/telora run main -C ontology                     -> 输出含非空 bindings 的参数化 SQL（含 Text 范围双 String bindings）
./bin/telora run verify -C ontology                   -> 9 组检查全部通过
./bin/telora run invalid -C ontology --best-effort    -> 14 类非法请求全部诊断且无 Plan/Query
./bin/telora check @test/ontology.telora -C ontology  -> status: ok
./bin/telora query exports @bin/main.telora -C ontology -> 入口接口可见
```

verify 覆盖：property fold、安全路径分类、请求覆盖（每个请求恰有一个投影）、
关系选择顺序、等值与范围筛选（computed dimension 复用规范表达式、Text 维度
Ge/Le 生成两个 String bindings）、未投影筛选维度、指标降序 + 维度升序、Top N、
bindings 顺序、profile 覆盖（含受限 profile 拒绝）、重复 lowering 确定性、
跨模块 prepared behavior。

invalid 覆盖：未知/未授权 measure、非法 measure 输入、未知/未授权 dimension、
缺失筛选能力（可分组但不可筛选的 `sku_prefix`）、非法筛选值、Flag 范围比较
失败（`review_verified` Ge）、Text 维度用 Number 值做范围比较失败、未请求排序
目标、非正 limit、measure grain 冲突、不可达筛选维度、fan-out-only 筛选维度。

筛选值规则（本轮按 Host 反馈修订）：`Text` 与 `Number` 维度都支持
`Eq/Ge/Le`（Text 沿用 String 字典序）；`Flag` 只允许 `Eq`；值类型必须与
value_kind 匹配，不能把 Text 伪装成 Number。

## 4. 限制与已知边界

- **L1（平台）**：typed property 发布时，payload 内**枚举数组元素**会丢失名义
  身份（单个枚举字段与 struct 数组不受影响），导致重建的 `qb.PlanProfile`
  被 QueryBuilder 拒绝。缓解：payload 只存 profile 原始数据（Bool + 枚举名
  String），lowering 时重建全新的 `qb.PlanProfile`。relations 的单个 join_kind
  字段不受影响，仍按标准算子构造 join。
- **L2（平台）**：decorator 参数位置的 enum singleton 不做声明枚举拓宽，因此
  带枚举/记录/Type 参数的 decorator 需先命名（见教程第 2 节）。
- **L3（平台）**：模块 def 不能前向引用尚未声明的类型（`TypeOf(X)` 要求 X 已
  声明），因此实体类型须先于引用其 Type 的 helper 声明（见 sample 布局）。
- **L4**：`type_desc.fields` 的 canonical 顺序按成员名排序（当前实现行为）；
  教程已注明 computed 表达式按 canonical index 引用成员。
- **L5**：computed 表达式只支持 QueryBuilder 标准标量（Substr/Length/Upper/
  Lower/Abs），字面量只支持 `Val`；不支持任意算术表达式（QueryBuilder 本轮
  scalar vocabulary 不包含算术）。
- **L6**：MeasureInput/DimensionInput 在 Plan 构造中不起作用（本轮 QB 算子
  无法表达加权聚合等），但仍作为能力有类型输入被校验并进入诊断。
- **L7**：fan-out-only 或 missing 目标一律阻止 Plan 发布；本轮没有把 fan-out
  join 写进 Plan 的路径（符合"任何不安全都阻止发布"）。
- **L8**：Flag 维度示例 `review_verified` 位于 Reviews（从 Products 基实体仅
  fan-out 可达），best-effort 下 Flag 范围比较失败之后还会追加一条
  "filter dimension not safely reachable"；严格 run 只暴露第一条（值校验先行）。

## 5. 跨模块行为

`sample.telora` 发布 payload 与 `lower_sample`；`main`/`verify`/`tests` 从不同
模块复用同一份 evidence payload 与 prepared closure，重复 lowering 结果逐字节
一致。
