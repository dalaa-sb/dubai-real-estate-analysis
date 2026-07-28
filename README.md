# Dubai Real Estate Market Analysis — Power BI Dashboard

An interactive Business Intelligence dashboard analyzing Dubai Land Department (DLD) property transactions to uncover pricing trends, community performance, and investment risk across Dubai's key residential markets.

## Overview

This project transforms raw DLD transaction records into an interactive Power BI dashboard that helps investors, analysts, and buyers understand where value and risk sit in the Dubai property market. It answers questions such as which communities and property types command the highest prices, how transaction value trends month to month, and how volume is distributed across property types.

## Objectives

- Clean and structure raw DLD transaction data for analysis.
- Build a relational data model linking transactions to a risk-reference table.
- Design KPI cards and visuals that surface pricing and transaction trends at a glance.
- Enable dynamic filtering by community, property type, and risk rating.

## Tools & Skills

| Category | Details |
|---|---|
| BI / Visualization | Microsoft Power BI (.pbix) |
| Data Prep | Microsoft Excel, Power Query |
| Modeling | Data relationships, DAX measures |
| Analysis | KPI design, data cleaning, market segmentation, risk analysis |

**Keywords:** Data Analysis · Business Intelligence · Power BI · Data Visualization · Dashboard · DAX · Data Modeling · Real Estate Analytics · KPI Reporting · Market Insights

## Dataset

Source data lives in `DLD_Transactions_2026.xlsx` and contains two sheets.

**DLD Transactions 2026** — the fact table:

| Field | Description |
|---|---|
| Transaction ID | Unique identifier for each sale |
| Community | Dubai Marina, Downtown Dubai, or Jumeirah Village Circle |
| Property Type | Apartment, Villa, or Penthouse |
| Price (AED) | Transaction value in AED |
| Size (SqFt) | Property area in square feet |
| Transaction Date | Date of sale |
| Risk Rating | Low / Medium / High |

**Risk Reference Sheet** — a lookup table mapping each community to its risk rating.

## Key Features

- KPI summary cards: total sales, number of transactions, and average price.
- Monthly transaction value trend across the year.
- Transactions broken down by property type.
- Total transaction value compared across communities.
- Interactive risk-rating slicer to filter the entire report.

## Key Insights

- AED 179M in total sales across 36 transactions, averaging AED 5.11M per deal.
- Downtown Dubai leads on total transaction value, followed by Dubai Marina, with Jumeirah Village Circle in the lower price band.
- Apartments dominate volume at 55.6% (20 transactions), ahead of Villas at 22.2% (8) and Penthouses at 19.4% (7).
- 2.78% of transactions (1 record) have a missing property type — flagged for data-quality review.
- Monthly transaction value is volatile, peaking sharply in April and again toward year-end, indicating seasonal market activity.

## Repository Structure

```
Dubai-Real-Estate-Market-Analysis/
├── DLD_Transactions_2026.xlsx        # Source dataset
├── Dubai_Real_Estate_Dashboard.pbix  # Power BI dashboard file
└── README.md
```

## How to Use

1. Download or clone this repository.
2. Install Power BI Desktop (free).
3. Open `Dubai_Real_Estate_Dashboard.pbix`.
4. Interact with the slicers to explore the data.

## Note

This is a small demo project built for testing and learning purposes.
