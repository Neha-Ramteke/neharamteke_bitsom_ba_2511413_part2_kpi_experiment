# Hypothesis Test Notes - Part 2 KPI Experiment

## Student Details

**Student Name:** Neha Abhiman Ramteke  
**Student ID:** BITSoM_BA_2511413  
**Generated On:** 28-06-2026 10:32

---

## 1. Business Decision Context

The company launched a new onboarding and activation campaign for a subscription-based digital product. Users were split into two groups:

- **Control group:** Existing onboarding experience
- **Treatment group:** New campaign experience

Leadership needs to decide whether the new treatment experience should be launched to all users.

---

## 2. Metric Being Tested

The metric tested is:

**30-Day Paid Conversion Rate**

This metric was selected as the North Star metric because it directly measures whether the new onboarding and activation campaign is helping more users become paying subscribers within the early customer lifecycle.

---

## 3. Hypotheses

### Null Hypothesis

H0: The Treatment group's paid conversion rate is less than or equal to the Control group's paid conversion rate.

### Alternative Hypothesis

H1: The Treatment group's paid conversion rate is greater than the Control group's paid conversion rate.

---

## 4. Test Type

A **one-tailed two-proportion z-test** was used.

This is a one-tailed test because the business question is directional. The company wants to know whether the Treatment campaign improves paid conversion compared with the Control experience.

---

## 5. Significance Level

The significance level used is:

**alpha = 0.05**

This means the result is considered statistically significant if the p-value is less than 0.05.

---

## 6. Test Inputs

| Input | Control | Treatment |
|---|---:|---:|
| User count | 690 | 710 |
| Converted users | 22 | 50 |
| Paid conversion rate | 3.19% | 7.04% |

---

## 7. Test Output

| Test Output | Value |
|---|---:|
| Absolute conversion lift | 3.85% |
| Relative conversion lift | 120.87% |
| Pooled conversion rate | 5.14% |
| Standard error | 0.011807 |
| Z statistic | 3.2640 |
| P-value | 0.000549 |
| Statistical decision | Reject H0 |
| Practical lift threshold | 1.00% |
| Practical decision | Meets practical lift threshold |

---

## 8. Decision Rule

If the p-value is less than 0.05, reject the null hypothesis and conclude that the Treatment group has a statistically significant improvement in paid conversion rate.

If the p-value is greater than or equal to 0.05, fail to reject the null hypothesis and conclude that there is not enough statistical evidence to confirm improvement.

---

## 9. Business Interpretation

Treatment shows statistically significant improvement in paid conversion rate.

The Treatment result should not be evaluated only on conversion improvement. Before recommending rollout, guardrail metrics such as refund rate, support ticket rate, days to convert, engagement score and revenue quality must also be reviewed.

---

## 10. Link to Business Recommendation

The hypothesis test provides evidence on the primary success metric. However, the final recommendation should combine:

1. Paid conversion rate improvement
2. Statistical significance
3. Practical business lift
4. Guardrail metric impact
5. Segment-level performance

The campaign should be launched only if the primary metric improves meaningfully and guardrail metrics do not show unacceptable risk.
