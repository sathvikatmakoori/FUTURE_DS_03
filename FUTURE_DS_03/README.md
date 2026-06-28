# Marketing Funnel & Conversion Performance Analysis

**Task 3 — Data Science & Analytics | Future Interns 2026**

A full marketing funnel analysis covering Q1 2026 performance across five funnel stages and six acquisition channels. The project surfaces drop-off points, benchmarks each conversion stage, and delivers five prioritized recommendations to improve revenue yield from existing traffic.

---

## Problem Statement

A business generating 124,580 visitors per quarter is converting only **0.83%** into paying customers — below the 1–2% industry benchmark. The goal was to identify *where* in the funnel the biggest losses occur and *which channels* should be scaled, optimized, or cut.

---

## Key Findings

| Insight | Detail |
|---|---|
| Biggest drop-off | Visitor → MQL at **92.4%** loss — top-of-funnel is the primary leak |
| Best channel by close rate | **Referral** — 22.1% close rate, highest avg deal ($6,400) |
| Most scalable channel | **Email** — 1.4% visitor-to-customer rate, nearly 3× average |
| Under-performer | **Paid Social** — 0.5% customer rate, lowest ROI on spend |
| Declining trend | Overall conversion slipped from 1.01% (Q4 2025) to 0.83% (Q1 2026) |

---

## Funnel Overview

```
Visitors        124,580   ████████████████████████████████  100%
MQL (Leads)       9,412   ██████                             7.6%   ← biggest gap
SQL (Qualified)   4,541   ███                                3.6%
Opportunity       1,426   █                                  1.1%
Customer (Won)    1,037   █                                  0.8%
```

---

## Files in This Repository

```
├── README.md
└── Marketing_Funnel_Analysis_Q1_2026.xlsx
    ├── Summary Dashboard     ← KPIs with QoQ deltas and status flags
    ├── Funnel Data           ← Stage-by-stage conversion with benchmark comparison
    ├── Channel Performance   ← 6-channel breakdown: lead rate, customer rate, revenue
    ├── Monthly Trend         ← Oct 2025–Mar 2026 month-over-month conversion tracking
    └── Recommendations       ← 5 prioritised actions with impact/effort ratings
```

---

## Excel Workbook Guide

### Color coding (industry standard)
- **Blue text** — hardcoded inputs (visitor counts, deal values); update these with your own data
- **Black text** — Excel formulas; auto-recalculate when inputs change
- **Red text** — drop-off figures highlighted for attention

### Sheet-by-sheet

**Summary Dashboard**
Top-level KPIs for Q1 2026 vs Q4 2025. QoQ change is formula-driven — paste updated actuals into columns B and C to refresh automatically.

**Funnel Data**
Enter raw stage counts in column B. Conversion rates, drop-off rates, and drop-off volumes all calculate automatically. Benchmark column shows industry ranges for quick gap identification.

**Channel Performance**
Enter visitor, lead, and customer counts by channel plus average deal size. Revenue, conversion rates, and share of total revenue all calculate via formula. Priority tags (Scale / Grow / Optimize / Reduce / Maintain) are manually set based on the analysis.

**Monthly Trend**
Six months of rolling data (Oct 2025–Mar 2026). Update B, C, D columns with monthly actuals. All five derived metrics recalculate automatically including MoM visitor growth.

**Recommendations**
Five prioritised recommendations with issue description, action, impact, effort, and P1/P2 priority rating.

---

## Recommendations Summary

| # | Priority | Recommendation |
|---|---|---|
| 1 | P1 – Critical | Fix visitor→MQL gap: audit CTAs, A/B test lead magnets, add exit-intent capture |
| 2 | P1 – Critical | Scale Email nurture sequences and bottom-of-funnel SEO content |
| 3 | P1 – Critical | Enforce <24hr SQL follow-up SLA; implement lead scoring |
| 4 | P2 – Important | Refine Paid Social audiences; launch mid-funnel retargeting |
| 5 | P2 – Important | Launch referral/affiliate program; add post-purchase referral incentives |

Fixing recommendation #1 alone — lifting the visitor-to-MQL rate from 7.6% to 9% — would generate approximately **1,780 additional leads per quarter** at current traffic levels with no increase in ad spend.

---

## Tools Used

- **Analysis & dashboard**: Claude (claude.ai) — interactive HTML/Chart.js dashboard
- **Spreadsheet model**: Python (`openpyxl`) → Excel `.xlsx`
- **Data**: Simulated dataset modelled on real SaaS/B2B funnel benchmarks

---

## Dataset

The dataset used is **simulated** and constructed to reflect realistic B2B SaaS funnel benchmarks sourced from:
- HubSpot State of Marketing Report 2025
- Forrester B2B Demand Generation Benchmarks
- Salesforce State of Sales Report 2025

To substitute your own data: replace the blue-text (input) cells in the Excel workbook. All formulas will recalculate automatically.

---

## Skills Demonstrated

- Funnel and conversion rate analysis
- KPI definition and QoQ benchmarking
- Channel attribution and ROI comparison
- Data-driven recommendation generation
- Excel financial modelling with formula-driven outputs
- Data storytelling and stakeholder communication

---

## How to Extend This Project

1. **Connect real data** — replace simulated inputs with exports from Google Analytics, HubSpot, or Salesforce
2. **Add cohort analysis** — track how conversion rates change by lead acquisition month
3. **Build a cost model** — add CAC (customer acquisition cost) and LTV by channel
4. **Automate** — schedule a Python script to pull CRM data and refresh the Excel model weekly
5. **Visualise** — import the Excel data into Power BI or Tableau for an interactive stakeholder dashboard

---

*Completed as part of Future Interns — Data Science & Analytics Track, Task 3 (2026)*
