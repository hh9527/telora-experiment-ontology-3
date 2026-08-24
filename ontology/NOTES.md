# A2 实现笔记：EnterpriseKnowledge eDSL

## 交付物

- `ontology/src/ontology.telora`：领域无关的 eDSL 核心（facts -> catalog ->
  安全路径 -> prepared lowering）。
- `ontology/src/example.telora`：虚构的 conference analytics 知识（非物流领域）。
- `ontology/src/knowledge_consumer.telora`：跨模块 consumer（复用同一份 prepared）。
- `ontology/src/bin/main.telora`：成功示例（Request -> Plan -> Query，含筛选/
  排序/Top N）。
- `ontology/src/bin/verify.telora`：17 项断言验证。
- `ontology/src/bin/invalid.telora`：16 类非法请求失败诊断。
- `ontology/tests/ontology.telora`：公共类型与模块契约检查。
- `ontology/DSL-TUTORIAL.md`、`ontology/PUBLIC-CONTRACT.md`、本文件。

`ontology/telora-deps.json` 未修改。未读取 QueryBuilder 设计/源码/tests/notes，
未读取企业 DOMAIN 或源码。

## 设计决策

1. **身份全部是 nominal TypeId**：实体身份 = 具名 Struct；能力（measure /
   dimension）身份 = 具名空 Struct（capability Type）。请求 `id` 字段是 `Type`。
   不使用 String/Atom 平行目录；`alias` 只是 SQL 渲染名。原因：实测 Telora 的
   struct 字段类型不接受 `Atom`（`fields.id.tag must be an Atom`），而 `Type`
   是合法字段类型且 `==` 按名义身份比较。

2. **decorator 配置参数只接受内建字面量**：实测用户枚举（`AggKind` 等）不能作为
   decorator 配置实参（`'Sum is not assignable to AggKind`）。因此 decorator 用
   Atom 字面量接收聚合/算子/种类/标量，在装饰期通过 `atom_to_*` 转换并 fail!
   未知值。属性载体仍存封闭枚举，公共类型保持精确。

3. **property 读取发生在 def 上下文**：实测 type provider 内部只能读取自身
   member property，不能跨类型读取（反射出的 `Type` 值作为 owner 被拒绝：
   `declared value owner is not a declared Type`）；而带 `TypeOf(E)` 参数的泛型
   def 可以读取任意已声明类型的 type/member property。因此实体清单由
   `collect_entity(T)`（泛型 def）显式收集，`prepare_root` 在 def 上下文完成
   验证与索引；这满足 DESIGN.md 的"root 显式列出实体、不依赖全局扫描"。

4. **grain 与路径**：所有 measure 必须位于同一基点实体（`fail!` 拒绝冲突）；
   维度实体经 BFS（仅 safe 边）选最短路径，同长度按关系目录索引序列字典序
   最小，深度上限 8，有向环稳定；fan-out 边只参与可达性分类（fan-out-only
   目标拒绝）。`base_paths`/`reach` 为每个实体预计算，hot path 只查索引。

5. **反向 fan-out 派生**（Host feedback 修复）：`@relation` 只挂在持有 FK 的
   字段上（物理方向 child -> parent）；preparation 用 `add_derived_fanout` 从
   每条 safe child -> parent FK 边派生反向 parent -> child fan-out 边。派生边
   只进入 `reach`（可达性分类），绝不进入 `base_paths`（safe path）或最终
   join。这样 `Session -> Feedback -> Response -> Rating` 链可被识别为
   only-via-fan-out，请求其维度产生
   `dimension target only reachable via fan-out relation` 且不发布部分
   Plan/Query。派生边的 `via_field` 无物理含义（置 0）。

6. **filter 语义**：measure 的 filter 是查询级人口过滤（全局 WHERE，`And`
   合并），字面量与过滤值绑定化。多人群指标应拆分为多请求（文档化限制）。

7. **profile 验证**：`assemble_plan` 最后调用 `qb.validate(plan, profile)`，
   越界 `fail!`。`prepared_narrow`（排除 `'Gt`）演示收窄 profile 的拒绝路径。

8. **参数化 filter/ordering/limit**（Host feedback 修复）：`QueryRequest` 增加
   `filters`（有类型维度筛选，`FilterRequest = {id, subject, op, input}`，op 取
   `Eq/Ne/Gt/Ge/Lt/Le`）、`ordering`（`OrderRequest = {target: OrderTarget,
   direction}`，`OrderTarget = enum { 'Measure(Type), 'Dimension(Type) }` 显式
   区分类别，目标必须是已请求能力）、`limit`（可选正整数 Top N）。筛选维度可
   不出现在 projections/group_by，但其实体路径并入 join（共享边去重）；多个筛选
   按请求顺序以 `And` 组合；值经 `value_to_val` 绑定化。排序只从已解析规范
   表达式构造 `OrderItem`（聚合调用或维度表达式），保持请求顺序以支持"指标降序
   + 维度升序"稳定 tie-break。limit 非正整数原子失败，成功写入 `Plan.limit`。

9. **筛选能力显式声明**（Host feedback 第二轮修复）：只有 `dimension_typed` /
   `computed_dimension_typed`（携带 kind）的维度可进入 filters；kind = None
   产生 `dimension has no filter capability` 原子失败。computed 维度筛选复用其
   规范表达式（`substr(created_at, ?, ?) >= ?`），内部字面量与筛选值都进入
   bindings，不退回原始列、不复制 capability。

## 验证结果

```text
./bin/telora run main -C ontology
  -> revision=conference-ontology-v1; projections=6; group_by=3; joins=1;
     ordering=[sum desc | s.track asc]; limit=5;
     sql=SELECT count(*) AS SessionCount, sum(s.capacity) AS TotalCapacity,
     avg(s.duration_min) AS AvgDuration, s.track AS Track,
     substr(s.created_at, ?, ?) AS CreatedMonth, sp.org AS SpeakerOrg
     FROM conference_sessions AS s
     INNER JOIN conference_speakers AS sp ON s.speaker_id = sp.speaker_id
     WHERE (((s.track = ?) AND (substr(s.created_at, ?, ?) >= ?))
       AND (substr(s.created_at, ?, ?) <= ?))
     GROUP BY s.track, substr(s.created_at, ?, ?), sp.org
     ORDER BY sum(s.capacity) DESC, s.track ASC LIMIT ?
     bindings=[1,7,AI,1,7,2026-04,1,7,2026-06,1,7,5]

./bin/telora run verify -C ontology
  -> checks=17 ok（property fold / 请求覆盖 / 关系选择 / profile 覆盖 /
     重复 lowering 确定性 / 跨模块 prepared behavior / 受控过滤 / 图算法 /
     路径字典序 / 派生反向 fan-out 边 / 示例反向 fan-out 链 / 等值筛选 /
     范围筛选 / 未投影筛选维度 / 排序 / Top N / computed 维度筛选）
     measures=5; dimensions=6; relations=5（author 声明）; base_paths=6

./bin/telora run invalid -C ontology --best-effort
  -> 16 个独立失败根全部产生诊断，summary status: "error"，无 Entry effect：
     unknown measure capability / unauthorized measure capability /
     unknown dimension capability / measure input mismatch x2 /
     dimension does not accept input / plan is out of profile /
     dimension target only reachable via fan-out relation（派生链 RatingScore）
     / unknown filter dimension capability / filter input mismatch /
     filter dimension target only reachable via fan-out relation /
     dimension has no filter capability（SessionTitle）/
     ordering measure target was not requested /
     ordering dimension target was not requested /
     limit must be a positive integer x2 / measure grain conflict /
     dimension target only reachable via fan-out relation（显式 FanOut 边）

./bin/telora check @test/ontology.telora -C ontology
  -> status: "ok"（revision、profile、实体清单、plan 有效、字面量绑定化、
     filter 绑定化、派生反向 fan-out 可达性、维度筛选、computed 筛选、
     排序与 Top N）

./bin/telora query exports @bin/main.telora -C ontology
  -> output: String
```

## 与 DESIGN.md 的对应

- metadata -> validated ontology root -> prepared `Fn(Request) -> Plan` ✓
  （`prepare_root` + `PreparedKnowledge.lower`）
- 实体用具名 Struct；member/type typed property 就近表达局部事实 ✓
- root 显式列出实体；provider 一次性收集/验证/发布 prepared payload ✓
- 六步 lowering（解析授权、输入校验、grain 兼容、推导维度实体并选安全路径、
  组装 Plan、profile 验证）✓
- 公共 API 不返回 Rejection/诊断数组；失败用 `fail!` 携带原始 subject ✓
- 热路径只消费 prepared 索引/路径/closure，不重扫 metadata/BFS ✓
- Plan 保留 revision、基础源、有序投影、与维度一致的 grouping、规范顺序的关系 ✓
- 受控表达式字面量绑定化，无预渲染 SQL ✓
- 参数化业务查询：有类型维度筛选（Eq/Ge/Le）、已请求能力排序、Top N ✓
- 不使用 Any/Dyn/native 擦除公共边界 ✓
- 成功示例调用 transform_sqlite 展示 Query（非 eDSL API）✓

## 限制与说明

- 请求 id 是 capability Type，外部 JSON intent 的 measure/dimension 业务
  vocabulary 与 TypeId 的映射由知识作者在边界处完成（本 eDSL 不复制领域事实）。
- `td.fields` 的 canonical member index 按字段名字母序（实测），eDSL 全程使用
  该索引，作者无需关心；join 方向与列映射经实体自身 facts 解析。
- 派生反向 fan-out 边的 `via_field` 无物理含义（置 0），且从不进入 join；
  公共 `relations` 只包含作者声明的 relation（SSOT），派生边体现为 `reach`
  分类。
- 排序目标必须是已请求能力（`OrderTarget` 显式区分 measure/dimension）；排序/
  筛选不引入额外投影或 group_by（筛选维度路径只并入 join）。
- 只有声明筛选能力（kind）的维度可筛选；computed 维度筛选复用其规范表达式。
- 聚合种类为 QB 子集（Count/Sum/Avg/Min/Max）；ScalarFn 为 QB 子集
  （Substr/Lower/Upper/Length/Trim/Abs/Round/Floor/Ceil）。
- 无顶层 `SELECT DISTINCT`（QB 边界）；`allow_distinct` 仅约束 `AggCall.distinct`，
  本 eDSL 的聚合不产生 distinct。
- 表达式深度由 QB `max_expr_depth = 32` 约束；本 eDSL 产出的表达式很浅。
