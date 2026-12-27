# CloudDesk – SaaS Churn & Cohort Retention Analysis

An end-to-end business analytics project using **Microsoft Excel and Power Query** to analyse customer churn, cohort retention and recurring revenue for a fictional B2B SaaS company.

![Executive Dashboard](https://github.com/harjyoti10/clouddesk-saas-churn-analysis/blob/main/clouddesk-saas-churn-analysis/project%20screenshot/executive-dashboard.png)

---

## 1. Project Overview

CloudDesk is a fictional subscription-based B2B SaaS company. This project investigates how customer acquisition, retention, cancellations and subscription changes affect recurring revenue.

**Business Objective:** Transform raw subscription data into meaningful insights that help management understand customer behaviour, identify revenue risks and make informed decisions.

### Key Business Questions

- How is customer retention changing over time?
- Which plans and customer segments contribute most to churned revenue?
- Which acquisition channels have stronger observed retention?
- What is driving changes in Monthly Recurring Revenue (MRR)?
- What actions could improve customer retention and revenue performance?

## 2. Dataset & Tools

| Dataset Attribute | Details |
|---|---|
| Customer records | 721 |
| Unique customers after duplicate investigation | 720 |
| Monthly customer snapshots | 8,805 |
| Historical period | July 2024 – June 2026 |
| Reporting period | January 2025 – June 2026 |
| Subscription plans | 3 |
| Acquisition channels | 3 |

**Tools Used:**
- Microsoft Excel
- Power Query
- GitHub

**Techniques Used:**
- Data cleaning and duplicate investigation
- Data validation and audit documentation
- PivotTables and Excel formulas
- MRR and churn analysis
- Cohort retention analysis
- Dashboard development
- Business insights and recommendations

> **Note:** The dataset is synthetic and represents a fictional B2B SaaS business.

## 3. Project Workflow

**Data Preparation → Data Validation → Analysis → Dashboard → Business Insights → Recommendations**

1. Prepared and reviewed customer and subscription data.
2. Investigated duplicate records and documented source-data exceptions.
3. Analysed customer activity, churn and recurring revenue.
4. Compared customer retention across acquisition cohorts and channels.
5. Built an executive dashboard and translated findings into management recommendations.

## 4. Dashboard & Analysis

### Executive Dashboard

The dashboard summarises customer activity, recurring revenue, churn and cohort performance.

![Executive Dashboard](https://github.com/harjyoti10/clouddesk-saas-churn-analysis/blob/main/clouddesk-saas-churn-analysis/project%20screenshot/executive-dashboard.png)

### Cohort Retention Analysis

Customers are grouped by acquisition period to examine retention at different lifecycle milestones. Newer cohorts are evaluated only against their available observation history.

![Cohort Retention Analysis](https://github.com/harjyoti10/clouddesk-saas-churn-analysis/blob/main/clouddesk-saas-churn-analysis/project%20screenshot/cohort-retention.png)

### MRR Movement Analysis

The analysis examines how new subscriptions, expansion, contraction, churn and reactivation contribute to changes in recurring revenue.

![MRR Movement Analysis](https://github.com/harjyoti10/clouddesk-saas-churn-analysis/blob/main/clouddesk-saas-churn-analysis/project%20screenshot/mrr-analysis.png)

### Data Quality & Audit

Source-data exceptions, investigation findings, reporting treatment and their impact are documented in the audit log.

![Data Audit Log](https://github.com/harjyoti10/clouddesk-saas-churn-analysis/blob/main/clouddesk-saas-churn-analysis/project%20screenshot/data%20audit-log.png)

## 5. Key Findings

| Metric / Finding | Result |
|---|---:|
| Active customers (June 2026) | 618 |
| Active MRR (June 2026) | ₹11,46,599 |
| Weighted average MRR per active customer | ₹1,855.34 |
| Cancellations | 107 |
| Churned MRR | ₹2,03,696.85 |
| Referral M12 retention | 90.41% |
| Paid M12 retention | 86.99% |
| Organic M12 retention | 83.78% |

### Revenue Growth Finding

Net New MRR declined from **₹3,75,957.10** in January–June 2025 to **₹1,46,064.25** in January–June 2026, a decrease of **61.15%**.

Lower New MRR was the largest contributor to this decline, accounting for **₹1,34,839.05 (58.65%)**.

### Customer Segment Finding

- Enterprise customers contributed **45.55% of churned MRR**, compared with approximately 35% of active MRR.
- Medium Business contributed **48.46% of churned MRR**, compared with approximately 38.93% of active MRR.

These findings highlight areas that deserve closer attention in retention planning.

## 6. Business Recommendations

Based on the analysis, the project proposes:

- **Investigate acquisition decline:** Examine the decrease in new customer acquisition and New MRR.
- **Protect Enterprise customers:** Strengthen retention efforts through proactive account reviews and usage monitoring.
- **Reduce Medium Business churn:** Investigate cancellations and consider targeted customer-success outreach.
- **Improve mid-lifecycle retention:** Develop a retention programme focused on the 4–12 month customer period.
- **Review acquisition quality:** Evaluate Paid acquisition performance and consider referral initiatives.
- **Manage subscription movements:** Monitor upgrades and downgrades to manage expansion and contraction revenue.

> These are proposed management actions, not implemented or tested business changes.

## 7. Workbook Contents

| Worksheet | Purpose |
|---|---|
| Executive Dashboard | Overall business performance overview |
| Business_Insights | Detailed analytical findings |
| Business_Recommendations | Proposed management actions |
| Business_Insights_Summary | Consolidated insights |
| Data_Audit_Log | Data-quality documentation |
| MRR_Movement_Analysis | Recurring revenue movements |
| Customer_Churn_Analysis | Customer cancellation analysis |
| Cohort_Retention_Rate | Cohort retention analysis |

**Suggested review order:** Start with the Executive Dashboard, explore the analysis worksheets, then review the Data Audit Log.

## 8. Project Presentation

A separate **11-slide presentation** provides a visual walkthrough of the business problem, methodology, dashboard, cohort retention, churn, MRR movements, key findings and recommendations.

📊 **[View CloudDesk Project Presentation](https://docs.google.com/presentation/d/1piD_bmX1LaWujSv1qHHCvznxbXKofm5Z/edit?usp=drive_link&ouid=100899059149088159033&rtpof=true&sd=true)**

## 9. Data Quality & Project Scope

- The dataset is synthetic and represents a fictional business.
- Findings identify patterns and associations; they do not establish causal relationships.
- Retention comparisons depend on cohort sizes and available observation periods.
- Marketing expenditure and sales pipeline data were not available.
- Two source-data exceptions remain documented as **Reviewed – Open** because source-system correction is outside the project scope.
- Power Query saved-output checks and numerical reconciliation were reviewed. This is not an independent certification of every query definition or refresh setting.
- The dashboard uses static reporting rather than globally connected slicers.

## 10. Project Outcome

This project demonstrates an end-to-end Excel analytics workflow, from data preparation and validation to business analysis, dashboard reporting and actionable recommendations.

**The goal was not just to calculate metrics, but to understand what the numbers reveal about a business.**

---

**Project:** CloudDesk – SaaS Churn & Cohort Retention Analysis  
**Tools:** Microsoft Excel | Power Query  
**Dataset:** Synthetic B2B SaaS subscription data
