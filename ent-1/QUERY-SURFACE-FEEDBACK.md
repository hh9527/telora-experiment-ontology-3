# Ent-1 公共查询面 Host 反馈

本轮不放行 `ent-1-query-surface`。A4 仅依据公共教程、契约和私有文字意图进行检视后，确认查询设计者无法确定构造合法筛选值。请修订公共文档与对应验证后重新提交。

## 阻断项

### 1. 公开业务筛选值的规范

请在不泄漏物理模型的前提下明确：

- `OrderMonth` 使用零填充 `YYYY-MM`，例如 `"2026-04"`；只有这个规范格式才能让 String 字典序与月份顺序一致；
- 给出月份 `Ge` + `Le` 的完整区间示例，并说明边界包含；
- `CustomerTier` 至少公开当前可用业务值，包括合法意图所需的 `"Gold"`；
- `OriginRegion` 至少公开当前可用业务值与业务含义，包括合法意图所需的 `"East China"`（华东）；
- 若取值集合并非封闭，明确哪些是示例、哪些是规范 vocabulary，避免查询设计者猜测。

### 2. 完整公开筛选 value 构造

`Filter.value` 使用 `qb.Val`，公共契约必须列出其所有公共变体及适用范围：`'String(String)`、`'Int(Int)`、`'Float(Float)`、`'Bool(Bool)`。当前 Ent-1 的可筛选维度均为 Text，应明确使用 `'String(...)`，并说明类型不匹配会失败。

### 3. 失败词汇与示例

明确 `DeliveryException` 保留在封闭 Dimension vocabulary 中是为了能够对未授权业务意图给出稳定诊断，它不能用于分组或筛选。补充一个不泄漏私有细节的失败示例。

## 回归要求

- 公共教程包含月份范围、Gold、East China、稳定排序与正整数 Top N 的通用组合示例，但不得照抄 A4 隐藏题的完整答案；
- query-surface 可执行测试至少验证 Text `Ge/Le`、非空 bindings 以及筛选值/limit 都进入 bindings；
- 文档仍不得出现表名、列名、alias、join path/mapping、SQL 片段或模板。

完成后重新提交 `ent-1-query-surface.a3`，供 A4 重新独立检视。
