<img width="635" height="357" alt="Repayment" src="https://github.com/user-attachments/assets/8d1b5275-963f-4d9a-ae21-ac430dd6f125" />
<img width="639" height="359" alt="SSSS 1" src="https://github.com/user-attachments/assets/1b312a55-8db4-4ff4-9811-4990ca44836c" />
# Bank-Loan-Analysis
# FinTrust Microfinance Bank — Loan Analysis & Business Performance Review

> **Power BI | SQL | DAX | Power Query** &nbsp;·&nbsp; Reporting Period: January – September 2024

---

## Project Overview

This project delivers an end-to-end loan portfolio analysis for a mid-sized microfinance bank operating across Lagos and Abuja. Working with three integrated datasets — customer records, loan transactions, and payment history — the analysis surfaces actionable intelligence on disbursement patterns, repayment behaviour, default risk, and product performance. The output is two production-ready Power BI dashboards that give management a real-time, data-driven view of portfolio health, replacing fragmented manual reporting with a scalable BI solution.

---

## Business Problem

The bank was experiencing rising default rates across certain loan products and customer segments, with no centralised visibility into *why* repayments were failing or *where* risk was concentrated. Without a structured analytical framework, management could not effectively distinguish high-performing segments from problematic ones, anticipate repayment shortfalls, or design targeted recovery strategies. The business risked escalating non-performing loan (NPL) ratios, capital erosion, and weakened market confidence.

---

## Objectives

The analysis was designed to answer four core questions:

1. How are loans distributed across products, customer types, branches, and time periods?
2. What is the repayment profile — and where are defaults concentrated?
3. Which customer segments and loan products drive the most risk?
4. What operational changes would meaningfully reduce defaults and improve recovery rates?

---

## Data Preparation

Raw data was ingested from customer, loan, and payment tables and processed through a structured pipeline before modelling:

- **Deduplication** across all three datasets to ensure record integrity
- **Date standardisation** for accurate time-series analysis
- **Categorical normalisation** of loan products, employment types, and regions
- **Unique key creation** to enable reliable cross-table joins
- **Missing value treatment** for credit scores, loan statuses, and payment modes
- **DAX measure development** for KPI computation within the data model

Tools used for transformation: **SQL** for data extraction and querying; **Power Query** for cleansing and loading; **DAX** for calculated measures and KPIs; **Power BI** for modelling, visualisation, and dashboard delivery.

---

## Tools & Technologies

`SQL` &nbsp;`Power Query` &nbsp;`DAX` &nbsp;`Power BI`

---

## Analysis & Key Insights

The analysis tells a clear story: the bank's portfolio is growing, but repayment is not keeping pace, and the risk is not evenly distributed.

**Portfolio Performance.** Total disbursements reached ₦1.51 billion against expected repayment of ₦1.70 billion, with ₦929 million still outstanding — producing a 16% portfolio default rate. Growth is real, but collection efficiency is the critical gap.

**Loan Product Risk.** Education and Personal loans carry disproportionately higher default rates compared to Salary Advance and SME products. This signals a structural mismatch between repayment schedules and actual borrower cash flow capacity in these categories.

**Regional Disparity.** Lagos Mainland and Abuja Kubwa record the highest default concentrations, while branches in Lekki and Ikeja perform comparatively better — indicating that geography, operational practices, and local engagement strategies all play a role in outcomes.

**Repayment by Employment Type.** Self-employed borrowers, despite receiving significant loan volumes, achieved ₦204 million in repayments, while students recorded the lowest repayment at ₦164 million — consistent with income irregularity and limited financial buffers in these segments.

**Seasonal Repayment Trends.** Monthly repayments peak at ₦86–90 million mid-year and fall sharply to ₦42–62 million at the start and end of the year, pointing to seasonal income cycles that the bank's current collection cadence does not adequately account for.

**Payment Channel Behaviour.** Repayments are distributed nearly equally across Cash, POS, and Bank Transfer. The high share of cash transactions creates reconciliation delays that may inflate reported outstanding balances and distort actual default metrics.

---

## Recommendations

The findings point to five high-priority interventions:

- **Collections strategy:** Introduce automated reminders and risk-tiered follow-up protocols; offer restructuring to high-risk borrowers before full default occurs.
- **Product redesign:** Extend tenors and introduce grace periods or income-aligned repayment models for Education and Personal loan products.
- **Regional alignment:** Benchmark and replicate best practices from high-performing branches in underperforming regions.
- **Segment-specific measures:** Implement direct salary deduction for salaried borrowers and weekly micro-repayment plans for self-employed clients; apply conservative exposure limits for student borrowers.
- **Digital payment adoption:** Incentivise Transfer and POS usage to reduce cash dependency, streamline reconciliation, and improve data accuracy across the portfolio.

---

## Conclusion

This project demonstrates how structured data preparation and interactive BI dashboards can transform fragmented loan records into a strategic decision-making tool. By pinpointing exactly where default risk is concentrated — by product, region, employment type, and payment behaviour — the analysis equips management to act with precision rather than policy-level assumptions. The Power BI solution is designed to scale as the portfolio grows, providing a reusable framework for ongoing performance monitoring.

---

## Skills Demonstrated

| Category | Skills |
|---|---|
| **Data Engineering** | SQL querying, Power Query (ETL), data cleaning, cross-table joins, missing value treatment |
| **Analytics & Modelling** | DAX measures, KPI design, segmentation analysis, trend analysis, risk profiling |
| **Data Visualisation** | Power BI dashboard development, multi-page report design, interactive filtering |
| **Business Intelligence** | Portfolio analysis, default risk assessment, repayment behaviour modelling |
| **Soft Skills** | Data storytelling, insight communication, recommendation framing for non-technical stakeholders |
