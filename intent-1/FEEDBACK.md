# A4 对公共查询面的检视意见

依据 `intent-1/INTENT.md` 的私有文字意图，检视最新修订的
`ent-1/QUERY-DESIGNER-TUTORIAL.md` 与 `ent-1/PUBLIC-QUERY-CONTRACT.md`。
总体结论：上一轮提出的三个具体问题均已在本轮修订中解决；两个意图都能用公共
词汇完全忠实表达，未发现剩余的具体歧义、缺口或不必要泄漏，不阻塞 Request
构造。

## 上一轮意见的处理状态（本轮修订已解决）

1. **`ordering` 数组优先级语义已说明。** 教程与契约均明确：`ordering` 数组
   顺序即排序优先级，第一个条目是主排序键，第二个条目是第一个打破并列的键，
   依此类推。与合法意图“订单数降序为主、月份/客户等级/地区名称依次升序”一致。
2. **`Value`/`Val` 公共变体与 JSON 编码已枚举。** 新增“输入值与绑定值的 JSON
   形状”章节：Request 输入使用 `Value` 编码（`"None"` 单元、`{"String": "..."}`
   标量，其余标量/复合形式因种类不匹配会被拒绝）；`bindings` 使用 `Val` 编码
   （`{"Int":n}`、`{"String": "..."}`、`{"Float":f}`、`{"Bool":b}`，无 `"None"`
   单元形式）。并说明二者是不同 nominal 类型，只是 `String` variant JSON 形状
   恰好相同。
3. **教程 JSON 示例 `input` 编码差异已解释。** 同一 `Value` 编码下不同 variant
   的规范 JSON 写法已由上述章节说明，不再构成误导。

## 确认无问题（供 Host 整合时参考）

- 合法意图（2026 年 4–6 月、Gold 客户、华东发货、按订单数降序取前 10 组）：
  - 指标：`OrdersCreated`（订单级）。
  - 筛选：`OrderMonth` `Ge "2026-04"` + `Le "2026-06"`（闭区间，与“4 月到 6 月
    期间”一致）；`CustomerTier` `Eq "Gold"`；`OriginRegion` `Eq "华东"`。三者
    均为 `FilterableDimensionId`，使用的 op（`'Eq`/`'Ge`/`'Le`）属于获准集合，
    `input` 为 `Value` 的 `'String`。
  - 分组维度：`OrderMonth`、`CustomerTier`、`OriginRegion`（订单级可达，业务
    定义与意图一致），三个维度完整保留。
  - 排序：`Measure(OrdersCreated) Desc` + `Dimension(OrderMonth) Asc` +
    `Dimension(CustomerTier) Asc` + `Dimension(OriginRegion) Asc`；目标均来自
    已请求项，数组顺序符合“订单数降序为主、相同时按月份/客户等级/地区名称升序”。
  - `limit`：`'Some(10)`（正整数 Top N）。
  - 指标与维度 grain 一致（订单级）。
- 非法意图 `OrdersCreated` + `ProductCategory` 分组：`ProductCategory` 仅货品行
  级可达，订单级只能经发散关系到达，契约与教程均明确拒绝。可忠实构造 Request
  并验证整体失败、无 Query，无需删除商品类别、改变指标 grain 或替换维度。
- 重复项行为、失败语义、确定性/参数化保证与两个意图相容。
