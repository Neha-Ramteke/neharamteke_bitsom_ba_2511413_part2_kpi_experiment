# Recommendation Memo - Part 2 KPI Experiment

## Student Details

**Student Name:** Neha Abhiman Ramteke  
**Student ID:** BITSoM_BA_2511413  
**Repository:** neharamteke_bitsom_ba_2511413_part2_kpi_experiment  
**Generated On:** 28-06-2026 10:36

---

## 1. Executive Summary

The company tested a new onboarding and activation campaign for a subscription-based digital product. Users were divided into a Control group with the existing onboarding experience and a Treatment group with the new campaign experience.

The primary business question was whether the Treatment experience should be launched to all users.

The North Star metric selected for this experiment is **30-Day Paid Conversion Rate**. This metric directly captures whether the campaign helps more users become paying subscribers within the early user lifecycle.

The Control paid conversion rate was **3.19%**, while the Treatment paid conversion rate was **7.04%**. The absolute lift was **3.85%**, and the relative lift was **120.87%**.

**Final Recommendation:** **Launch only for selected segment**

The treatment shows positive evidence on the North Star metric, but guardrail or segment-level risks require a controlled rollout. The recommended action is to launch only for stronger-performing segments while continuing monitoring for weaker or risky segments.

---

## 2. Business Problem Statement

Leadership needs to decide whether the new onboarding and activation campaign should be rolled out beyond the experiment group.

The decision impacts:

- New users entering the subscription product
- Product and growth teams responsible for onboarding
- Revenue teams expecting paid conversion improvement
- Support teams who may face additional user issues
- Finance teams monitoring revenue quality and refunds

The metric expected to improve is **30-Day Paid Conversion Rate**. However, the decision cannot be based only on conversion improvement. The company must also monitor refund rate, support ticket rate, engagement score, days to convert, revenue quality and segment-level declines.

Evidence required before recommendation includes:

1. Control vs Treatment comparison
2. Statistical evidence from hypothesis testing
3. Practical lift in the North Star metric
4. Guardrail metric review
5. Segment-level performance review

---

## 3. North Star Metric

### Selected North Star Metric

**30-Day Paid Conversion Rate**

### Why this metric was selected

This metric was selected because the campaign is designed to improve onboarding and activation, and the most important business outcome is whether more users become paying subscribers within 30 days.

### Why other metrics are supporting metrics

Metrics such as landing page visit rate, trial start rate and onboarding completion rate are important but they are intermediate steps. They show movement through the funnel but do not directly confirm revenue-generating conversion.

Engagement score, refund rate, support ticket rate and days to convert are guardrail or supporting metrics because they help evaluate whether the conversion improvement is healthy and sustainable.

### Connection to business growth

Higher paid conversion rate can increase subscriber base, revenue and return on acquisition effort. If the Treatment experience converts more users without increasing negative outcomes, it supports scalable business growth.

### Risk of optimizing blindly

If the company optimizes only for conversion, it may attract low-quality conversions, increase refund requests, increase support burden, reduce engagement or create negative outcomes in specific user segments.

---

## 4. KPI Tree Explanation

The KPI tree breaks the North Star metric into four main drivers:

1. **Acquisition Quality**
   - Landing page visit rate
   - Traffic source mix
   - Region and device fit

2. **Activation Progress**
   - Trial start rate
   - Onboarding completion rate
   - Early engagement score

3. **Conversion Intent**
   - Paid conversion rate
   - Days to convert
   - Plan type conversion

4. **Revenue Quality**
   - Average revenue per user
   - Revenue per converted user
   - Refund-adjusted quality

Guardrail metrics included in the KPI tree are:

- Refund rate
- Support ticket rate
- Days to convert
- Engagement score
- Segment-level decline

The KPI tree is saved as:

`outputs/kpi_tree.png`

---

## 5. Experiment Result Summary

| Metric | Control | Treatment | Change |
|---|---:|---:|---:|
| Paid conversion rate | 3.19% | 7.04% | 3.85% |
| Average revenue per user | 51.97 | 54.25 | 2.28 |
| Refund rate | 0.00% | 0.42% | 0.42% |
| Support ticket rate | 14.78% | 24.79% | 10.01% |
| Average engagement score | 57.03 | 62.94 | 5.91 |
| Average days to convert | 8.86 | 6.40 | -2.46 |

---

## 6. Hypothesis Test Interpretation

The hypothesis test was performed on the North Star metric: **30-Day Paid Conversion Rate**.

| Test Item | Result |
|---|---|
| Test used | One-tailed two-proportion z-test |
| Null hypothesis | Treatment conversion rate is less than or equal to Control conversion rate |
| Alternate hypothesis | Treatment conversion rate is greater than Control conversion rate |
| Z statistic | 3.26 |
| P-value | 0.000549 |
| Statistical decision | Reject H0 |
| Practical decision | Meets practical lift threshold |

**Business interpretation:** Treatment shows statistically significant improvement in paid conversion rate.

---

## 7. Guardrail Analysis

The campaign should not be judged only by paid conversion rate. The following guardrails were reviewed:

| Guardrail Metric | Control | Treatment | Change | Risk Status | Interpretation |
|---|---:|---:|---:|---|---|
| Refund rate | 0.00% | 0.42% | 0.42% | No major risk | Higher refunds may indicate dissatisfaction, poor-fit customers, or low-quality conversions. |
| Support ticket rate | 14.78% | 24.79% | 10.01% | Risk | Higher support tickets may increase operational burden and indicate onboarding confusion. |
| Average days to convert | 8.86 | 6.40 | -2.46 | No major risk | Longer conversion time may reduce campaign efficiency and delay revenue realization. |
| Average engagement score | 57.03 | 62.94 | 5.91 | No major risk | Lower engagement may mean the new onboarding improves conversion but weakens early product usage. |
| Revenue quality / ARPU | 51.97 | 54.25 | 2.28 | No major risk | Lower ARPU may indicate lower-value conversions even if conversion rate improves. |

Guardrail conclusion:

- Major guardrail risks identified: **1**
- High-risk sufficient-sample segments: **1**
- Moderate-risk sufficient-sample segments: **14**

---

## 8. Segment-Level Insight

The experiment was also reviewed by region, device type, traffic source and plan type.

**Best-performing segment:** traffic_source = Referral with conversion lift 8.52%

**Weakest-performing segment:** traffic_source = Social with conversion lift -1.69%

Top segment-level observations:

| Segment Type | Segment Value | Control Users | Treatment Users | Conversion Lift | Risk Status | Issues Observed |
|---|---|---:|---:|---:|---|---|
| traffic_source | Referral | 81 | 91 | 8.52% | Moderate segment risk | Refund rate increased; Support ticket rate increased |
| plan_type | Free | 360 | 366 | 6.23% | Moderate segment risk | Refund rate increased; Support ticket rate increased |
| region | North | 201 | 180 | 5.41% | Moderate segment risk | Support ticket rate increased; ARPU declined |
| device_type | Tablet | 55 | 56 | 5.32% | Moderate segment risk | Support ticket rate increased |
| traffic_source | Paid Search | 155 | 176 | 4.96% | Moderate segment risk | Refund rate increased; Support ticket rate increased |

Segment review is important because an overall lift can hide poor performance in specific user groups. If any major segment has lower conversion, lower engagement, higher refunds or higher support burden, rollout should be more cautious.

---

## 9. Final Recommendation

**Recommendation:** **Launch only for selected segment**

The treatment shows positive evidence on the North Star metric, but guardrail or segment-level risks require a controlled rollout. The recommended action is to launch only for stronger-performing segments while continuing monitoring for weaker or risky segments.

This recommendation is based on:

1. Paid conversion rate lift
2. Hypothesis test result
3. Practical lift threshold
4. Guardrail metric review
5. Segment-level risk review

---

## 10. Risks and Limitations

1. The experiment measures short-term 30-day behavior only.
2. Long-term retention and customer lifetime value are not directly measured.
3. Revenue outliers were flagged but not removed because high-value users may be valid business outcomes.
4. Segment-level results should be interpreted carefully where sample sizes are small.
5. Days to convert is available only for converted users.
6. The test evaluates conversion improvement, but post-launch monitoring is still required.

---

## 11. Next Steps

1. Review the campaign outcome with product, growth, support and finance teams.
2. Monitor refund rate and support ticket rate after any rollout.
3. Track retention and renewal behavior beyond 30 days.
4. Investigate weak or risky segments before full-scale launch.
5. If recommendation is not full launch, run a follow-up experiment with refined targeting or messaging.
6. Create a post-launch monitoring dashboard for conversion, revenue quality and guardrail metrics.

---

## 12. Files Supporting This Memo

| File | Purpose |
|---|---|
| `analysis/experiment_analysis.xlsx` | Cleaned and prepared experiment analysis |
| `analysis/hypothesis_test_notes.md` | Hypothesis setup and test interpretation |
| `outputs/kpi_tree.png` | KPI tree image |
| `outputs/experiment_summary.xlsx` | Control vs Treatment summary and segment analysis |
| `outputs/recommendation_memo.md` | Final recommendation memo |
