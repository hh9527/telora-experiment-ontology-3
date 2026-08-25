# EnterpriseKnowledge eDSL Host 反馈

本轮不放行 `edsl`。请修复以下阻断项并重新提交 `edsl.a2`。

## 阻断：Text 维度必须支持 Ge/Le

Ent-1 的领域契约明确要求 `OrderMonth`、`CustomerTier`、`OriginRegion`、`ProductCategory` 这些 String 维度支持 `Eq/Ge/Le` 参数化筛选。可见合法场景包含：

```text
OrderMonth >= "2026-04" AND OrderMonth <= "2026-06"
```

当前 eDSL 将 `Ge/Le` 限制为 `ValueKind::Number`，因此会错误拒绝这个合法请求。

请明确并实现：

- `Text` 与 `Number` 都可使用 `Eq/Ge/Le`；
- `Flag` 只允许 `Eq`；
- Text 比较沿用 QueryBuilder/SQLite 的 String 字典序语义；
- 类型与 binding 必须匹配，不能把 Text 伪装成 Number；
- 更新 `check_filter_value`、公共契约、教程、NOTES、合法演示与非法测试；
- 添加可执行回归，至少覆盖 Text 的 `Ge`/`Le` 成功及 Flag 的范围比较失败；
- 合法月份区间必须形成两个 String bindings，失败路径不得发布部分 Plan/Query。

## 本轮非阻断观察

A3 还发现指标级“必需关系”、computed member index 易漂移、关系目标 Type 获取易错、profile 枚举数组 String 往返等摩擦。这些先保留在 `ent-1/EDSL-FEEDBACK.md` 作为实验发现；本次修订不要扩张范围或重做公共模型。
