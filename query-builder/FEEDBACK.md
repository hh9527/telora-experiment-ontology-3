# QueryBuilder Host 反馈

本轮不放行 `qb`。A2 与 A3 独立检视后确认同一个阻断缺口；请完整修订实现、测试、公共契约与教程，并重新运行 GOAL 中全部验证命令。

## 阻断项

### 1. 排序必须能引用聚合结果

当前 `OrderItem.expr: ValueExpr` 无法表达合法的 Top N 计划：

```text
ORDER BY COUNT(orders.id) DESC, <dimensions> ASC
```

请让 `order_by` 能结构化表达聚合排序。优先采用清晰且封闭的公共类型，例如令排序表达式覆盖 `SelectExpr`；也可使用有严格验证的投影引用，但不能用预渲染 SQL 或物理裸列冒充聚合结果。

必须新增回归，至少验证：

- 聚合指标降序 + 一个或多个维度升序；
- `operators`/profile 能识别排序表达式中出现的聚合、distinct 和 scalar 能力；
- SQL 与 bindings 的顺序逐字节确定；
- 非法排序表达式仍然失败且不产生部分 Query。

### 2. 明确并实现 Top N 的正整数语义

ontology 契约要求 Top N 的 `limit` 为正整数。请让 `validate` 与 `transform_sqlite` 拒绝 `limit <= 0`，统一教程、公共契约、错误消息与测试，避免 SQLite `LIMIT -1` 退化为无限制。

## 同轮修正文档与契约

- 修正教程示例中 `allow_distinct: 'False` 与示例使用 distinct aggregate 的矛盾。
- 明确 `PlanProfile` 细化数组为空时表示该类能力均不允许。
- 明确单个筛选直接使用具体 BoolExpr，不构造少于两个元素的 `And`/`Or`。
- 明确 `joins` 数组顺序就是规范关系选择与渲染顺序。
- 明确 order_by 的表达式边界以及 eDSL 对“只能排序已选投影”的职责。

完成后提交新的 `qb.a1`，供 A2/A3 重新独立检视。不要只修改文档来绕过可执行验证。
