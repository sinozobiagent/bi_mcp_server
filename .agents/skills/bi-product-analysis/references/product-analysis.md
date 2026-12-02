# 产品经营与订阅诊断

本模块面向海外 App 产品经理，回答“经营表现变化在哪里、订阅质量是否变化、哪些产品假设值得验证”。
只使用当前身份能够查询的 BI 聚合报表。它不提供用户事件明细、产品改版执行或实验因果结论。

## 先确定可比问题

明确项目、业务目标、查询日期、数据时区、对照区间及用户已知的版本发布／活动背景。
用户未提供目标时可先描述同龄历史与分层差异，注明目标未提供，不能替用户设置行业达标线。
“本月”与“最近30天”、安装日与交易日、自然日与同期日龄分别确认；不将近期未成熟样本直接与成熟样本比较。

已有真实结果足以回答时先分析，不为填满框架额外调用报表。需要新数据时明确本次缺少的字段，
按 `bi-query` 获取候选与数据。诊断需要完整明细时，按需读取
[基础查询的完整分页规则](../../bi-query/references/analysis-pagination.md)并串行补齐；用户要求只分析现有结果时不补数。
完整性核验前，结论只覆盖已取得范围，不能给全量排名或全量贡献占比。

## 选择报表和指标

经营规模与利润变化先查日报表；安装同期的订阅激活、试用、付费与收入查 IAP 同期表；
留存、版本／国家／用户标签差异查用户标签分析；第 N 次续订及退款质量查同期续订退款表。
跨报表仅在对象、时间窗和口径已核对时比较，不把自然日经营收入与安装同期累计收入强行对账。

先读 [共享指标口径](../../bi-query/references/metric-semantics.md)，涉及同期指标再按需读
[同期群周期与返回映射](../../bi-query/references/cohort-metrics.md)。公式、单位、分母、
退款处理和源代码依据由共享口径维护，本模块不另设第二套定义。契约没有的指标或不支持的筛选明确说明，
不根据英文近义词、DTO 名称或开源示例拼参数。以下只是常用映射，实际选择值和权限仍以服务契约为准。

| 工具 | 指标选择值 | 原始行返回路径 | 产品问题 |
| --- | --- | --- | --- |
| `bi_daily_report_list` | `revenue` | `data.rows[*].revenue` | 预估收入规模 |
| `bi_daily_report_list` | `gross_margin` | `data.rows[*].grossMargin` | 预估毛利变化 |
| `bi_iap_subscribe_report` | `total_activated_users` | `data.rows[*].totalActivatedUsers` | BI激活指标变化 |
| `bi_iap_subscribe_report` | `activated_ratio` | `data.rows[*].activatedRatio` | BI激活率变化 |
| `bi_iap_subscribe_report` | `total_purchasers` | `data.rows[*].totalPurchasers` | 付费用户规模 |
| `bi_iap_subscribe_report` | `purchase_ratio` | `data.rows[*].purchaseRatio` | BI付费率变化 |
| `bi_iap_subscribe_report` | `weekly_trial_ratio_d000` | `data.rows[*].weeklyTrialRatio` | 全部周期周试用率 |
| `bi_iap_subscribe_report` | `weekly_trial_purchase_ratio_d000` | `data.rows[*].weeklyTrialPurchaseRatio` | 全部周期周试用转标率 |
| `bi_iap_subscribe_report` | `total_iap_revenue` | `data.rows[*].totalIapRevenue` | 订阅收入口径 |
| `bi_query_ab_ltv_index_page` | `total_cohort_ltv_d7` | `data.rows[*].totalCohortLtvD7` | 成熟D7的同期价值 |
| `bi_query_ab_ltv_index_page` | `cohort_retention_rate_d7` | `data.rows[*].cohortRetentionRateD7` | 成熟D7的用户活跃留存 |
| `bi_query_ab_ltv_index_page` | `cohort_subscription_user_retention_ratio_d7` | `data.rows[*].cohortSubscriptionUserRetentionRatioD7` | 首单订阅后D7活跃留存 |
| `bi_query_ab_ltv_index_page` | `subscription_retention_ratio` | `data.rows[*].subscriptionRetentionRatio` | 订阅状态存续 |
| `bi_iap_renew_refund_report` | `weekly_renew_purchasers_d1` | `data.rows[*].metrics.weeklyRenewPurchasersD1` | 第1次周续订人数 |
| `bi_iap_renew_refund_report` | `weekly_renew_rate_d1` | `data.rows[*].metrics.weeklyRenewRateD1` | 第1次周续订率 |
| `bi_iap_renew_refund_report` | `refund_ratio_uv` | `data.rows[*].refundRatioUv` | 用户退款质量 |
| `bi_iap_renew_refund_report` | `refund_ratio_pv` | `data.rows[*].refundRatioPv` | 订单退款质量 |

分组只选当前报表真实支持的维度。用户标签报表的 `app_version` 是安装应用版本，不能自动当作
发生交易时的版本；`custom_column` 是集合标题，必须先按所选项目获取真实标签键，
按共享查询规则构造动态分组。标签并不天然代表随机实验组，多个标签也不天然互斥。
商品、用户标签、页面等筛选在不同报表分别核对；不能把 IAP 的 SKU 控件复制到用户标签报表，
也不能因为 DTO 有字段就宣称页面漏斗已经可查。

## 解释数据而不是套用框架

先核对 `code/msg`、实际日期／时区、分页和刷新信息；业务失败不是零或空样本。
对每个实际指标建立简短口径卡：对象、窗口、单位、周期／续订期次、来源及可比状态。
字段被裁剪时只分析仍可见内容，不从其他查询拼回。金额默认 USD；原币字段按原单位标注。

留存、LTV、ROI 比较使用共同成熟且已刷新完成的同期群；涉及首单订阅后日龄或第 N 次续订时，
不能只按安装日期判定成熟。已有字段非空不证明观察窗口已结束；刷新与起算事件无法确认时
标为“成熟度未验证”，限制结论。用户明确要求不成熟周期时可展示原值并注明，不能据此判定策略优劣。

使用原始 `sum` 解释全局汇总，并核对它与当前明细的统计范围。不要平均行百分数或 ROI，
不要相加跨分组去重留存人数；缺少完整基数时不重算总体比例。零、null、字段缺失和无行分别保留。
用户标签的 LTV、活跃留存、订阅状态存续、续订和退款是不同概念；不以名称相近相互替代。

需要描述变化时，同时保留当前值、可比历史值和统计窗口。比例差异优先使用百分点，
不要将百分点误写为相对百分比；历史值为零时相对变化无定义，说明基数为零而非生成无穷增长。
计算使用 Decimal 等十进制精度并记录输入，不根据四舍五入显示值反推出不存在的用户数。

将分层差异用于定位待查问题：版本、国家、渠道构成变化可能影响总体值，
聚合改善不能直接归因于产品改版。重复观察、渠道混杂、样本规模和窗口长度需说明，
当前报表不足以计算可靠置信区间或显著性时明确未验证，不能把定性证据强度写成统计概率。

## 结论与产品建议

把回答区分为三类，允许数据不足时不给确定性诊断：

- **事实**：实际值、同口径差异、范围、刷新时间及所依据的原始字段。没有实质差异时直接说明。
- **假设**：哪些产品／订阅环节值得调查，支持与反对证据，以及尚未排除的渠道和人群差异。
- **建议**：优先检查项、可实施的产品实验或补数需求，预期观察指标、成熟窗口和复查条件；
  不承诺收益，不代替用户执行实验或产品变更。

结论开头说明最需要决策的观察，随后给可复核指标卡和必要图表。每条建议引用实际证据，
标明适用项目／版本／标签、可检索的原始对象名称、查询接口与参数、已取分页范围和未验证项。
按工作区要求交付可预览 HTML；不得把历史模拟用例或静态检查说成本次真实数据验收。

## 当前不能由这些报表证明的能力

事件级漏斗、功能采用率、DAU/MAU、MRR/ARR、NPS、用户级路径、价格弹性、实验因果和长期预测，
均不能由上述聚合字段自动取得。可以提出待验证的研究问题，不能虚构指标、补造事件或绕过 MCP 运行 SQL。
没有随机分流与完整实验设计证据，不做“改版导致提升”的结论；没有支持目标的可比数据，不自行创建告警阈值。
不自动创建监控、安排后台查询或把宽泛分析请求解释为全页取数授权。

方法来源与改编说明见 [开源来源与许可](open-source-notices.md)，来源审计时读取。
