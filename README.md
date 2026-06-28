# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Student Details

**Student Name:** Neha Abhiman Ramteke  
**Student ID:** BITSoM_BA_2511413  
**Course:** Business Analytics with Gen & Agentic AI  
**Repository Name:** neharamteke_bitsom_ba_2511413_part2_kpi_experiment  

---

## 1. Business Context

This project analyzes an onboarding and activation campaign for a subscription-based digital product company.

The company tested two user experiences:

- **Control Group:** Existing onboarding experience
- **Treatment Group:** New onboarding and activation campaign experience

Leadership needs to decide whether the Treatment campaign should be launched to all users.

The decision impacts new users, product teams, growth teams, revenue teams, finance teams and support teams.

---

## 2. Business Problem Statement

The business problem is to determine whether the new onboarding and activation campaign improves early user conversion enough to justify rollout.

The decision requires evidence on:

1. Whether the Treatment group improves paid conversion.
2. Whether the improvement is statistically meaningful.
3. Whether the improvement is practically meaningful.
4. Whether guardrail metrics such as refund rate, support ticket rate, engagement score and days to convert remain acceptable.
5. Whether any important user segment shows risk or decline.

---

## 3. Dataset Description

The dataset used is:

`data/campaign_experiment_data.xlsx`

The prepared analysis dataset contains **1400 user-level records**.

The dataset includes experiment group, user journey events, conversion status, revenue, refund request, support tickets, engagement score and segmentation fields such as region, device type, traffic source and plan type.

### Group Distribution

| Experiment Group | User Count | Percentage |
|---|---:|---:|
| Treatment | 710 | 50.71% |
| Control | 690 | 49.29% |

---

## 4. Required Folder Structure

```text
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx
├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md
├── outputs/
│   ├── kpi_tree.png
│   ├── experiment_summary.xlsx
│   └── recommendation_memo.md
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
└── README.md
```

---

## 5. North Star Metric Selected

The North Star metric selected for this experiment is:

**30-Day Paid Conversion Rate**

### Why this metric was selected

This metric directly measures whether the new onboarding and activation campaign helps more users become paying subscribers within the early user lifecycle.

### Why other metrics are supporting metrics

Landing page visit rate, trial start rate and onboarding completion rate are important funnel metrics, but they are intermediate indicators. They do not directly confirm paid business conversion.

Refund rate, support ticket rate, days to convert, engagement score and revenue quality are guardrail metrics because they help evaluate whether the conversion improvement is healthy and sustainable.

### Business growth connection

If more users convert to paid subscribers without harming refund rate, engagement, support load or revenue quality, the campaign can support scalable growth.

### Risk of optimizing blindly

If the company optimizes only for conversion, it may increase low-quality conversions, refund requests, support burden or poor engagement.

---

## 6. KPI Tree Summary

The KPI tree is saved as:

`outputs/kpi_tree.png`

The KPI tree includes:

1. North Star Metric: 30-Day Paid Conversion Rate
2. Primary KPI Drivers:
   - Acquisition Quality
   - Activation Progress
   - Conversion Intent
   - Revenue Quality
3. Sub-drivers under each primary driver
4. Guardrail metrics:
   - Refund Rate
   - Support Ticket Rate
   - Days to Convert
   - Engagement Score
   - Segment-Level Decline

---

## 7. Experiment Analysis Approach

The experiment analysis was performed using the following steps:

1. Preserved the original dataset in the required `data/` folder.
2. Checked missing values.
3. Checked Control and Treatment group counts.
4. Checked duplicate user IDs.
5. Checked invalid binary values in funnel and conversion fields.
6. Checked revenue outliers using the IQR method.
7. Checked segment distribution across experiment groups.
8. Created Control vs Treatment metric comparison.
9. Created segment-level analysis by region, device type, traffic source and plan type.
10. Performed hypothesis testing on paid conversion rate.
11. Evaluated guardrail metrics before final recommendation.

---

## 8. Data Quality and Preparation Checks

| Check | Result / Handling |
|---|---|
| Missing values | Total missing values reviewed: 1350 |
| Duplicate user IDs | Duplicate user IDs were flagged; first user-level record retained for analysis |
| Invalid binary values | Invalid binary values found: 0 |
| Revenue outliers | Revenue outliers flagged: 72 |
| Segment distribution | Region, device type, traffic source and plan type reviewed across Control and Treatment |
| Days to convert | Missing days_to_convert accepted for users who did not convert |

Revenue outliers were flagged but not removed because high-value converted users may be valid business outcomes.

---

## 9. Experiment Summary

| Metric | Control | Treatment | Change |
|---|---:|---:|---:|
| Paid conversion rate | 3.19% | 7.04% | 3.85% |
| Relative conversion lift | - | - | 120.87% |
| Average revenue per user | 51.97 | 54.25 | 2.28 |
| Refund rate | 0.00% | 0.42% | 0.42% |
| Support ticket rate | 14.78% | 24.79% | 10.01% |
| Average engagement score | 57.03 | 62.94 | 5.91 |
| Average days to convert | 8.86 | 6.40 | -2.46 |

The detailed experiment summary is available in:

`outputs/experiment_summary.xlsx`

---

## 10. Hypothesis Test Summary

The hypothesis test was performed on the North Star metric: **30-Day Paid Conversion Rate**.

| Test Item | Result |
|---|---|
| Test used | One-tailed two-proportion z-test |
| Null hypothesis | Treatment paid conversion rate is less than or equal to Control paid conversion rate |
| Alternative hypothesis | Treatment paid conversion rate is greater than Control paid conversion rate |
| Significance level | 5% |
| Z statistic | 3.26 |
| P-value | 0.000549 |
| Statistical decision | Reject H0 |
| Practical decision | Meets practical lift threshold |

The hypothesis test notes are saved in:

`analysis/hypothesis_test_notes.md`

---

## 11. Guardrail Metrics Considered

The campaign was not evaluated only on conversion improvement. The following guardrail metrics were reviewed:

| Guardrail Metric | Control | Treatment | Change | Risk Status |
|---|---:|---:|---:|---|
| Refund rate | 0.00% | 0.42% | 0.42% | No major risk |
| Support ticket rate | 14.78% | 24.79% | 10.01% | Risk |
| Average days to convert | 8.86 | 6.40 | -2.46 | No major risk |
| Average engagement score | 57.03 | 62.94 | 5.91 | No major risk |
| Revenue quality / ARPU | 51.97 | 54.25 | 2.28 | No major risk |

Major guardrail risks identified: **1**

---

## 12. Segment-Level Insights

The experiment was reviewed across region, device type, traffic source and plan type.

**Best-performing segment:** traffic_source = Referral with conversion lift 8.52%

**Weakest-performing segment:** traffic_source = Social with conversion lift -1.69%

Top segment observations:

| Segment Type | Segment Value | Control Users | Treatment Users | Conversion Lift | Risk Status |
|---|---|---:|---:|---:|---|
| traffic_source | Referral | 81 | 91 | 8.52% | Moderate segment risk |
| plan_type | Free | 360 | 366 | 6.23% | Moderate segment risk |
| region | North | 201 | 180 | 5.41% | Moderate segment risk |
| device_type | Tablet | 55 | 56 | 5.32% | Moderate segment risk |
| traffic_source | Paid Search | 155 | 176 | 4.96% | Moderate segment risk |

Segment-level analysis is important because an overall improvement can hide poor performance among specific user groups.

---

## 13. Final Recommendation

**Final Recommendation:** **Launch only for selected segment**

This recommendation is based on:

1. Paid conversion rate improvement
2. Statistical significance
3. Practical conversion lift
4. Guardrail metric risk
5. Segment-level performance

The detailed recommendation memo is available in:

`outputs/recommendation_memo.md`

---

## 14. Output Files

| File | Purpose |
|---|---|
| `data/campaign_experiment_data.xlsx` | Original experiment dataset |
| `analysis/experiment_analysis.xlsx` | Prepared dataset, data checks and hypothesis test output |
| `analysis/hypothesis_test_notes.md` | Hypothesis framing and test interpretation |
| `outputs/kpi_tree.png` | KPI tree image |
| `outputs/experiment_summary.xlsx` | Control vs Treatment and segment analysis |
| `outputs/recommendation_memo.md` | Final business recommendation memo |
| `README.md` | Project documentation |

---

## 15. Screenshots Included

| Screenshot | Description |
|---|---|
| `screenshots/summary_metrics.png` | Control vs Treatment summary table |
| `screenshots/hypothesis_test_output.png` | Hypothesis test output evidence |
| `screenshots/kpi_tree_preview.png` | KPI tree preview |

---

## 16. Assumptions

1. 30-Day Paid Conversion Rate is the correct North Star metric for the campaign.
2. The experiment groups are assumed to be randomly assigned.
3. Revenue outliers were flagged but not removed.
4. Missing days_to_convert values are acceptable for users who did not convert.
5. A 5% significance level was used for hypothesis testing.
6. A 1 percentage point absolute lift was used as a practical significance threshold.

---

## 17. Limitations

1. The analysis focuses on 30-day outcomes only.
2. Long-term retention and lifetime value are not directly available.
3. Some segment-level results may have smaller sample sizes.
4. The experiment does not explain why users requested refunds or support.
5. Post-launch monitoring is still required even if the campaign is launched.

---

## 18. Final Submission Checklist

- Repository name follows the required naming rule.
- Required folder structure is followed.
- Dataset is placed in the correct folder.
- KPI tree image is included.
- Experiment analysis workbook is complete.
- Hypothesis test notes are complete.
- Experiment summary is complete.
- Recommendation memo is complete.
- README is complete.
- Required screenshots are included.
- Repository should be public or evaluator-accessible.
