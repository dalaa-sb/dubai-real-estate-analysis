# Dubai Real Estate Market Analysis

**Power BI dashboard on pricing, community performance and risk across three Dubai residential markets**

> ⚠️ **Sample data, not real DLD records.** The 35 transactions are practice data that only follow the structure of Dubai Land Department records. The prices and findings below do not describe the real market.

> **Key insight:** Two transactions priced at ~25× the market rate per sq ft were inflating the headline numbers. Excluding them corrects the average deal from **AED 5.11M to AED 2.9M** and removes the false "April and November peaks".

![Dashboard overview](assets/dashboard-overview.png)

---

## Overview

A buyer or investor looking at Dubai property wants three answers fast: where prices sit, which communities hold value, and how much risk comes with each. This dashboard puts those answers on one page, with a risk-rating slicer that filters the whole report.

**Data:** a 35-transaction practice dataset built on the structure of Dubai Land Department (DLD) records, covering Dubai Marina, Downtown Dubai and Jumeirah Village Circle (Jan–Nov 2026).

## Approach

| Step | What I did |
|---|---|
| **Prepare** | Structured the transactions in Excel and Power Query; added a risk-reference lookup per community |
| **Model** | Related the fact table to the risk table; built DAX measures for sales, volume and average price |
| **Visualise** | KPI cards, monthly value trend, property-type mix and value by community |
| **Validate** | Checked price per sq ft across all records and flagged anomalies before drawing conclusions |

## Findings (sample data)

- **Location drives value.** Median price per sq ft: Downtown Dubai **AED 1,790**, Dubai Marina **AED 1,580**, JVC **AED 1,020**.
- **Apartments carry the volume.** 20 of 35 deals, at an average of AED 1.5M.
- **Penthouses carry the value.** 6 deals averaging AED 7.4M, almost five times an apartment.
- **Villas offer the most space per dirham.** Around AED 870 per sq ft, the lowest of any property type.

## Data Quality

| Issue | Impact | Action |
|---|---|---|
| TXN-1008 (penthouse, 1,050 sq ft, AED 45M) and TXN-1035 (apartment, 1,020 sq ft, AED 38M) | ~AED 40,000 per sq ft against a norm of ~1,470; created the April and November spikes | Flagged as likely entry errors and excluded from the findings above |
| Blank row picked up on import | Dashboard shows 36 transactions and a "(Blank)" property type | Excluded; the dataset holds 35 records |

The dashboard visuals show the data as imported. The findings above use the corrected figures.

## Business Takeaway

A dashboard is only as trustworthy as its outliers. Two mistyped prices were enough to invent a seasonal trend and inflate the average by more than 75%. Validating price per sq ft before reporting is a quick check that protects every decision made from the numbers.

![Total transaction value by community](assets/value-by-community.png)

## Skills Demonstrated

Power BI · DAX · Power Query · Data Modelling · KPI Design · Data Validation · Outlier Analysis · Data Storytelling

## Files

| File | Contents |
|---|---|
| `Dubai_Real_Estate_Dashboard_Dalaa_El_Sabbagh.pbix` | Power BI report |
| `Dubai_Real_Estate_Dashboard_Dalaa_El_Sabbagh.pdf` | Static export of the dashboard |
| `DLD_Transactions_2026.xlsx` | Sample transactions and risk-reference sheets |

Open the `.pbix` in Power BI Desktop (free) and use the Risk Rating slicer to explore.
