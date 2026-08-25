# QueryBuilder 设计说明（NOTES）

## 1. 设计选择

### 类型分解

- 公共类型集中在 `src/types.telora`，全部是封闭的具名声明；`src/lib.telora`
  是唯一公共入口并 re-export 全部公共类型与函数。
- 枚举 variant payload 是单个具名类型（语言约束：variant payload 必须是一份
  Type metadata，不能是多个参数或匿名 tuple）。因此 `ScalarCall`、`Comparison`
  是显式 struct：`'Scalar(ScalarCall)`、`'Compare(Comparison)`。
- `ValueExpr`（列/值/标量）与 `BoolExpr`（比较/And/Or/Not）分离，使 filter
  在结构上必须是布尔表达式，投影/分组使用 `ValueExpr`。
- `SelectExpr = 'Value(ValueExpr) | 'Agg(AggCall)` 让聚合只出现在投影与排序中；
  `OrderItem.expr: SelectExpr` 使 ORDER BY 可以结构化排序聚合结果
  （Top N：`ORDER BY count(...) DESC, dimension ASC`），不使用预渲染 SQL 或
  物理裸列冒充聚合结果。
- 标识符与用户值分离：表名/别名/列名是 String 字段（经过
  `^[A-Za-z_][A-Za-z0-9_]*$` 校验并以双引号引号输出）；动态数据只能是
  `Val`，一律进入 bindings。

### 验证与失败模型

- 按 DESIGN.md 要求，验证能力是 fail-based：`validate(profile, plan)` 返回
  原 Plan，发现 profile 越界 / 非法结构 / 无效标识符 / 未绑定值时 `fail!`，
  不发布部分 Query。
- 失败消息带类别前缀：`profile:`（越界算子）、`structure:`（非法结构/无效
  标识符/未知别名/标量 arity/AND/OR 元素数/limit 非负）、`transform:`
  （本版本防御性路径）。
- 同时提供纯 Bool 谓词 `operators` / `profile_accepts` / `plan_within_profile`，
  供需要非失败式判断的调用方使用（例如 verify 与测试断言）。
- 校验内容：
  - 标识符词法（regex 整串匹配，模块级编译一次）；
  - 列引用别名必须已知（基础源别名 + 全部 join 别名），别名不重复；
  - `Substr` 严格 2/3 参，`Length/Upper/Lower/Abs` 严格 1 参（包括排序表达式
    中的标量调用）；
  - `And`/`Or` 至少 2 个操作数；
  - `limit` 必须为正整数（Top N 语义；拒绝 `limit <= 0`，避免 SQLite
    `LIMIT -1` 退化为无限制）；
  - profile 覆盖：filter/join/aggregation/distinct/group/order/limit 开关、
    join kind、aggregate function、scalar function 细化；聚合/distinct/scalar
    能力同时扫描投影与排序表达式。
- 聚合一致性（如 GROUP BY 与投影列的 SQL 语义关系）交由 SQLite 语义，不做
  额外限制：SQLite 允许无 GROUP BY 的整表聚合，也允许 GROUP BY 下选择任意
  行的非聚合列。

### SQLite 具体化

- 渲染使用 `Fragment {sql, bindings}` 中间值：每个渲染函数返回 SQL 片段与
  该片段内按源码顺序收集的绑定值；组合时同步拼接，保证占位符与 bindings
  一一对应。
- 规范顺序：`SELECT / FROM / JOIN / WHERE / GROUP BY / ORDER BY / LIMIT`。
- 标识符输出为 `"alias"."column"` 双引号形式（符合 SQLite 且规避保留字）。
- 所有值（filter 值、substr 参数、limit 值）都渲染为 `?` 并进入 bindings。
- `LIMIT ?` 绑定 Int；`count(distinct ...)` 由 `AggCall.distinct` 控制。

### 模块布局

```
src/types.telora      公共类型
src/validate.telora   校验、operators、profile_accepts、validate、full_profile
src/sqlite.telora     Fragment 渲染、transform_sqlite、build_query
src/lib.telora        公共 re-export（外部依赖者导入 query-builder/lib.telora）
src/bin/main.telora   合法 Plan -> 参数化 Query 展示
src/bin/verify.telora profile 覆盖、顺序、确定性验证
src/bin/invalid.telora 非法 Plan：诊断且无 Query
tests/query-builder.telora 公共契约检查
```

## 2. 验证结果

以下命令全部按 GOAL.md 验证通过（最后一次运行结果，含 Host 反馈修订后重验）：

- `./bin/telora run main -C query-builder`
  输出 `revision: demo-orders-1`、`profile: full (plan accepted: true)`、
  SQL 与 `bindings: [1, 3, 100, "gold", 25]`。ORDER BY 展示聚合降序
  （`count(distinct "o"."id") DESC`）+ 维度升序（`"c"."name" ASC`）。
- `./bin/telora run verify -C query-builder`
  输出 `verify: all expectations passed`，覆盖：
  - 确定性（两次转换 SQL/bindings 逐字节一致）；
  - 规范顺序（期望 SQL 与绑定序列精确匹配）；
  - operators() 摘要（join_kinds=[Left], aggs=[Count], scalars=[Substr]）；
  - profile 覆盖（full 接受；受限 profile 拒绝对应越界能力；
    minimal profile 接受 simple Plan）；
  - Top N 回归：ORDER BY 聚合降序 + 维度升序的 SQL/绑定逐字节确定；
    operators/profile 识别排序表达式中的聚合、distinct、scalar 能力；
    非法排序表达式由 invalid 演示；
  - limit 正整数语义（`limit = 1` 通过，`limit <= 0` 由 invalid 演示）。
- `./bin/telora run invalid -C query-builder --best-effort`
  输出 8 条 `telora.run/v1` 诊断（`structure: scalar call has invalid arity`
  （投影与排序各一条）、`structure: invalid SQL identifier`、
  `structure: column references unknown alias`、
  `profile: distinct aggregate not allowed`、`profile: join not allowed`、
  `structure: limit must be a positive integer`，以及 output 的未知别名失败），
  summary `status: "error"`，无 Entry effect。
- `./bin/telora check @test/query-builder.telora -C query-builder`
  summary `status: "ok"`，覆盖公共类型构造、full_profile 内容、
  operators() 摘要、profile 决策、validate 返回原 Plan、transform 精确 SQL
  与绑定、确定性、profile 不改变语义、多条件 join、bool 表达式渲染、
  占位符数与绑定数一致、ORDER BY 聚合/scalar 回归、limit 正整数。
- `./bin/telora query exports @bin/main.telora -C query-builder`
  返回 `output: String`。

## 3. 反馈修订记录

Host 反馈（`qb-feedback`）要求两个阻断修复，均已落实并重验：

1. **排序必须能引用聚合结果**：`OrderItem.expr` 由 `ValueExpr` 改为 `SelectExpr`；
   `operators`/profile 对聚合、distinct、scalar 能力的识别同时扫描投影与排序
   表达式；新增回归（聚合降序+维度升序、排序中的 scalar、非法排序表达式失败）。
2. **Top N 正整数语义**：`validate` 与 `transform_sqlite` 拒绝 `limit <= 0`
   （`structure: limit must be a positive integer`）。
3. 文档同步：修正教程中 `allow_distinct` 示例矛盾；明确空细化数组语义、
   单个筛选直接用 `BoolExpr`、`joins` 顺序、order_by 表达式边界与 eDSL
   “只能排序已选投影”职责。

## 4. 限制与后续

- 只实现 SQLite；`Val` 不含 Bytes（公共 JSON/codec 边界应排除 Bytes）。
- 没有顶层 `SELECT DISTINCT` 算子；`allow_distinct` 只约束聚合 distinct。
- 标量 vocabulary 为 `Substr/Length/Upper/Lower/Abs`；聚合为
  `Count/Sum/Avg/Min/Max`。扩展 vocabulary 需同步扩展 profile 细化与校验。
- join ON 的别名检查是“已知别名全集”检查（允许引用后续 join 的别名）；
  更严格的“只能引用已加入表”约束留给执行层。
- `transform:` 失败路径是防御性的：当前封闭 vocabulary 下，结构合法的 Plan
  均可被 SQLite 具体化。
- 不使用递归函数；所有遍历都用 `array.fold` / `array.all` / `array.any` 表达，
  无 fuel 深度依赖。
