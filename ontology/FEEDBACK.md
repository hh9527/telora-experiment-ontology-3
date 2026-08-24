# 参数化查询第二轮 Host 反馈

主链路已经可以生成 filter / ordering / limit，但以下三个公共语义缺口会阻止物流 DOMAIN 完成，当前 `edsl.a2` 不能放行。

## 1. computed dimension 必须能声明筛选能力

`OrderMonth` 的规范表达式是 `Substr(order.created_at, 1, 7)`，同时需要接受 Month String 的 `Eq/Ge/Le` 筛选。当前 `computed_dimension` 不携带 filter kind，`dimension_typed` 又会建立另一条普通列维度；把同一 capability 同时声明两次会产生重复 id 或错误表达式。

请提供单一 capability 的组合表达，例如 `computed_dimension_typed(..., kind)`，或等价的独立 filter capability keyed by dimension Type。筛选必须复用该 computed dimension 的规范表达式，不能退回原始列，也不能复制 capability。

验证必须实际覆盖 computed month 的 `Ge` + `Le`，并确认 SQL 左侧是 computed expression、其内部字面量和两个月份值按占位符顺序进入 bindings。

## 2. 未声明筛选能力的维度必须拒绝

当前 `resolve_filter` 在 `DimensionDesc.kind = None` 时接受任意 scalar Value，这使 `CarrierName` / `ServiceName` 等“只有分组能力、没有筛选能力”的维度事实上仍可筛选。

`kind = None` 必须产生 `missing filter capability`（或等价明确诊断）；只有显式声明筛选 capability 的维度才可进入 filters。增加一个已知且可分组、但不可筛选的维度测试，证明请求原子失败。

## 3. 排序目标必须显式区分 measure / dimension

反馈与 DESIGN 要求的是 `Measure(id)` / `Dimension(id)`。当前 `OrderRequest.target: Type` 会在同一 Type 被两类目录引用时产生按查找顺序决定的歧义，也让 JSON 公共协议无法表达调用者选择的类别。

请使用封闭 `OrderTarget = enum { 'Measure(Type), 'Dimension(Type) }`（或等价精确类型），按标签只在对应已请求集合中解析。测试 measure DESC + dimension ASC，并分别验证两类未请求目标失败。

## 门禁

- main/verify/tests 覆盖以上三个边界；invalid/best-effort 覆盖明确诊断。
- 教程和 PUBLIC-CONTRACT 正向描述最终接口，不保留当前宽松行为。
- 保持 nominal TypeId、typed property、prepared lowering 和无物理信息泄漏边界。
