# 产品与投放分析：共享 BI 指标口径卡

按本次工具、选择值、周期、返回路径（rows或sum）和计算阶段核对，不根据同名指标跨报表替换公式。
本卡记录已核实固定源码的定义；运行版本、真实响应和网页对照独立验证。源码可解释计算规则，不能证明当前线上数值已复算通过。
需要具体指标才读取本卡及契约；取数仍遵循基础Skill。金额默认USD，不替换BI原始值。

## 先核对记录

每个实际使用指标保留：tool、selector、period、responsePath、rows/sum阶段、分子、分母、金额/百分比单位、缩放/舍入、观察截止/成熟度、null与零分母规则、契约版本和来源确认状态。
未返回分子分母时使用BI原值，并标注不可独立复算；不能用别的指标凑分母，不能将当前页合计冒充sum。
保留零、null和缺失；百分比不能简单平均，位图去重人数不能跨组直接相加。可加金额也须确保分组互斥及完整性。

## 用户标签分析（bi_query_ab_ltv_index_page）

| 选择值 / 返回字段 | 已核实口径 | 展示及边界 |
| --- | --- | --- |
| total_cohort_ltv_dN / totalCohortLtvDN | 同期IAP收入 / (installs + reattrbutions)；不含广告收入，分母不含redownloads | USD/人，BI保留2位；分母0时null；只比较共同成熟N日龄 |
| cohort_retention_rate_dN / cohortRetentionRateDN | N日留存位图去重人数 / (installs + reattrbutions) | 服务已×100、HALF_UP保留2位，展示加% |
| total_subscription_ratio / totalSubscriptionRatio | 订阅人数 / (installs + reattrbutions) | 服务已×100，不能只用installs重算 |
| total_subscription_cancel_ratio / totalSubscriptionCancelRatio | 取消订阅人数 / 订阅人数 | 服务已×100，分母为0保留null |
| subscription_retention_ratio / subscriptionRetentionRatio | 1 - 取消订阅人数/订阅人数 | 表示订阅存续，不是第N次续订或用户活跃留存 |
| cohort_subscription_user_retention_ratio_dN / cohortSubscriptionUserRetentionRatioDN | 首单订阅后N日活跃人数 / 订阅人数 | 服务已×100；首单后日龄不等于安装日龄 |
| refund_ratio_uv / refundRatioUv | 退款用户数 / 付费用户数 | 用户口径，服务已×100 |
| refund_ratio_pv / refundRatioPv | 退款订单数 / 付费订单数 | 订单口径，服务已×100，不能替换UV |

明细与汇总空值阶段不同：明细部分分子先COALESCE为0，汇总相应表达式未必做同样处理；只按实际rows/sum及对应路径核对，不要求未核对的空值互相相等。

N仅使用当前契约登记周期。留存人数由位图聚合去重，分组组成变化不能直接解释为版本/标签导致改善。
动态标签按真实项目候选选择；集合标题、自定义标签键、用户标签及SKU不是同一字段。不能凭其他报表支持SKU就宣称本报表也支持。

## IAP同期（bi_iap_subscribe_report）

| 选择值 / 返回字段 | 已核实口径 | 不得替换 |
| --- | --- | --- |
| cpi / cpi | cost / (installs + reattrbutions) | 不只除新增人数，不加redownloads |
| cpa / cpa | cost / totalActivatedUsers | 激活CPA，不是付费CPA |
| purchase_cpa / purchaseCpa | cost / totalPurchasers | 付费CPA，不与cpa混用 |
| total_roi / totalRoi | 累计totalRevenue / cost | 累计值不是固定D7；展示缩放以当前契约/返回字段为准 |
| roi_dN / roiDN | N日广告及IAP收入 / cost | 固定日龄；服务已×100后展示加% |
| weekly_roi_dN / weeklyRoiDN | N日周订阅收入 / 剩余周订阅成本 | 不是周收入/cost；服务已×100，保留原值 |
| weekly_trial_ratio_d000 / weeklyTrialRatio | 周试用人数 / (installs + reattrbutions) | d000为全部周期，不是D0 |
| trial_purchasers / trialPurchasers | 全类型试用付费人数（试用转付费） | 不能代替周试用付费人数或周转标分子 |
| weekly_trial_purchase_ratio_d000 / weeklyTrialPurchaseRatio | 周试用转标人数 / 周试用人数 | 不以新增或全部付费人数作分母 |
| weekly_renew_1st_ratio / weeklyRenew1stRatio | 首次周续订人数 / 周付费人数 | 首次续订比例，不是安装Day1留存 |


周试用转标率的分子对应 `weeklyTrialPurchasers`，分母对应 `weeklyTrialUsers`，与全类型 `trialPurchasers` 的人群范围不同。
输出契约登记 `weeklyTrialPurchasers` 不表示本次可查询或已返回；是否可选按当前工具契约，是否可用按本次授权响应，不能把返回字段名当作指标选择值或补回被权限裁剪的字段。
禁止用 `trialPurchasers / weeklyTrialUsers` 复算周转标率；即使样本数值相等，也不能证明全类型人数就是周分子。
本次同一 rows/sum 阶段的合法周分子或分母未返回时，仅引用原 `weeklyTrialPurchaseRatio`，标明不可独立复算；不借全类型、月、季、年或其他阶段人数凑齐分子分母。

剩余周订阅成本 = cost - 月/季/年/终身/单次非退款订阅收入 - 全部广告收入。
IAP同期SQL明细用NULLIF(分母,0)；内存汇总路径仅正周成本计算，不能将负分母、null或明细/汇总差异“修正”为0。
缺少任何构成项时不重建此分母，也不能为了让结果吻合而改口径。不同工具中的weekly ROI须单独看其计算阶段。
使用subTimeZone=8选择北京时间分区，0是UTC（网页称账户时区）；timeZone不能替代subTimeZone。

## ROI趋势与续订退款

- `bi_iap_cohort_roi_trend_report` 的 `total_roi_d0` 至 `total_roi_d10` 对应 `metrics.totalRoiD0` 至 `metrics.totalRoiD10`：全部类型为11项，不是七类77项。周期是安装同期日龄。
- 趋势表按类型使用不同分母；周订阅剩余成本的定义与该入口计算阶段一起核对。该路径分母≤0返回null，原比率先四位舍入，再按服务规则展示百分比。不能套用IAP同期的负分母行为，也不强求跨报表同名ROI相等。
- `bi_iap_renew_refund_report` 的 `weekly_renew_rate_d1` → `metrics.weeklyRenewRateD1`：d1是第1次续订，不是Day1。按订阅类型、期次、观察成熟度和当前字段契约解释。
- 续订退款的 `refund_ratio_uv/refundRatioUv` 与 `refund_ratio_pv/refundRatioPv` 分别是退款用户/付费用户、退款订单/付费订单；保留返回百分数，不再统一×100。

## IAA、经营日报及证据边界

IAA同期的固定日龄ROI、留存等原始比值通常由网页×100展示；IAP同期及ROI趋势相应字段已由服务×100，不能对整份响应统一缩放。
IAA自然日与24H、hour/day_hour及H-N分别核对；日＋H-N的消耗及其衍生指标不准确，不作为确定性预算依据。
日报表是自然日经营口径；预估收入、应收、预估毛利分别解释，收入减消耗不等于净利润。
固定D7/D30仅对已经完整观察且刷新完成的cohort比较，字段非空不能证明成熟。未知刷新时明确未验证。
版本、标签、渠道的聚合差异只支持观测与假设；不证明功能因果、广告增量、素材疲劳或实际收益提升。

## 口径复核

当前部署契约与本卡口径冲突时停止该项确定性诊断，记录版本/口径待核对，不能声称线上已验证。
