# Bank Customer Churn Analysis (SQL & Power BI)

## Objective

This end-to-end banking analytics project investigates customer attrition across 10,000 European retail banking accounts using PostgreSQL and Power BI—moving beyond descriptive churn counts to quantify **$185.59M in deposits at risk** and define targeted retention rules.

## Tools & Technologies

* **SQL (PostgreSQL):** Data ingestion, segmentation views (`vw_customers_clean`), and KPI validation
* **Power BI Desktop:** Executive 2-color dashboard design (Deep Navy & Alert Coral), interactive filtering, and DAX modeling
* **Excel / CSV:** Raw-to-clean dataset preparation

## Dataset

* **Domain:** Retail Banking Customer Churn (`Clean_and_merged_Bank_churn.csv`)
* **Records:** 10,000 retail banking customers across France, Germany, and Spain

| Column | Description |
| :--- | :--- |
| `CustomerId` | Unique customer identifier |
| `CreditScore` | Customer credit score |
| `Geography` | Country of customer (France, Germany, Spain) |
| `Gender` | Male / Female |
| `Age` | Customer age |
| `Tenure` | Years with the bank |
| `Balance` | Account deposit balance (`$`) |
| `NumOfProducts` | Number of bank products held (1–4) |
| `HasCrCard` | Credit card holder flag (`1` = Yes, `0` = No) |
| `IsActiveMember` | Account activity status (`1` = Active, `0` = Inactive) |
| `EstimatedSalary` | Estimated annual salary (`$`) |
| `Exited` | Churn indicator (`1` = Churned, `0` = Retained) |

## Key Findings (Verified on 10,000 Accounts)

* **Overall Attrition & Deposit Exposure:** `2,037` customers churned (**20.37% churn rate**), putting **$185.59M** (**24.26%** of total `$764.86M` deposits) at risk.
* **Germany Concentration:** Germany churns at **32.4%** (`814` exits, **$97.97M** at risk)—double France (**16.2%**) and Spain (**16.7%**) and over half of all lost deposits.
* **Inactivity & Age Cliff:** Inactive members churn at **26.9%** vs. **14.3%** for active members; among **Inactive Age 45+** accounts, churn spikes to **67.2%** (**$60.36M** at risk).
* **Product-Bundle Anomaly:** Two-product customers are the retention sweet spot (**7.6%** churn), whereas 3–4 product holders suffer **85.9%** churn (**82.7%** at 3 products, **100%** at 4 products; **$24.51M** at risk).

## Executive Retention Playbook

1. **Prioritize German High-Balance Accounts:** Deploy dedicated relationship-manager outreach in Germany, where **$97.97M** (52.8% of total balance at risk) is concentrated.
2. **Automate 60-Day Inactivity Triggers for Age 45+:** Intervene with personalized engagement before dormant mid-career/senior accounts hit the **67.2%** churn cliff.
3. **Audit & Simplify 3–4 Product Bundles:** Investigate fee stacking and onboarding friction on multi-product accounts while nudging single-product customers (**27.7%** churn) toward the sticky 2-product bundle (**7.6%** churn).

## Dashboard Preview

![Bank Customer Churn Dashboard](image1.png)

## Repository Contents

* `Bank Customer Churn Dashboard.pbix` — Executive Power BI Desktop dashboard
* `Create Table.sql`, `view in sql.sql`, `KPI Analysis.sql` — PostgreSQL schema, analytical views, and KPI queries
* `Clean_and_merged_Bank_churn.csv` — Clean and raw datasets
* `image1.png` — Dashboard preview screenshot
* `README.md` — Project documentation and retention strategy

## Author

Kulraj Singh
