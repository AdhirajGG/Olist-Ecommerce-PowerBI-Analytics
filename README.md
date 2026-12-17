# Olist E-Commerce Business Intelligence & Analytics Dashboard

An end-to-end Microsoft Power BI business intelligence solution analyzing the Olist Brazilian E-Commerce public dataset (2016–2018) across revenue performance, product category dynamics, customer retention, RFM segmentation, delivery logistics, and seller performance.

**Author:** Adhiraj Singh Chauhan  
**Tools:** Microsoft Power BI, Power Query (M), DAX, Dimensional Data Modeling  
**Report Format:** Power BI Desktop (`.pbix`) & Exported PDF Report (`.pdf`)

> **Note:** No live interactive Power BI Service link is published because an eligible organizational Power BI Service account is not available. All four dashboard pages are embedded below as high-resolution screenshots, and both the full `.pbix` file and `.pdf` report are included in the repository.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem & Objectives](#business-problem--objectives)
- [Dataset Source](#dataset-source)
- [Technology Stack](#technology-stack)
- [Data Model & Architecture](#data-model--architecture)
- [Dashboard Pages & Visuals](#dashboard-pages--visuals)
- [Key Performance Indicators](#key-performance-indicators)
- [Key Business Insights](#key-business-insights)
- [Actionable Recommendations](#actionable-recommendations)
- [Project Limitations](#project-limitations)
- [Repository Structure](#repository-structure)
- [How to Open & Use](#how-to-open--use)
- [Technical Documentation](#technical-documentation)
- [License & Attribution](#license--attribution)

---

## Project Overview

This project transforms raw multi-table e-commerce operational data from **Olist** (a Brazilian department store marketplace) into an executive-ready analytical model and four-page interactive Power BI report. The solution covers **99,441 orders**, **96,096 unique customers**, **112,650 units sold**, and **R$13.59 million** in gross item revenue.

---

## Business Problem & Objectives

Marketplace platforms like Olist operate across thousands of independent sellers, diverse product categories, and geographically dispersed regions. Without unified visibility, leadership faces challenges in:
- Tracking gross item revenue growth and category-level contribution.
- Understanding whether revenue is driven by new customer acquisition or repeat purchases.
- Identifying high-value vs. churning customer segments.
- Pinpointing regional delivery bottlenecks and understanding how late deliveries relate to customer satisfaction.

**Objectives:**
1. Build a clean, star/snowflake-style dimensional data model separating order-level and order-item-level granularities.
2. Develop standardized DAX KPIs for revenue, growth, retention, RFM segmentation, and delivery SLAs.
3. Deliver four focused dashboard pages tailored to executive, merchandising, retention, and operations stakeholders.

---

## Dataset Source

- **Dataset:** Brazilian E-Commerce Public Dataset by Olist
- **Source:** [Kaggle — Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Coverage:** Historical marketplace transactions from 2016 to 2018 across 9 relational CSV tables (orders, order items, payments, reviews, customers, sellers, products, geolocation, and Portuguese-to-English category translations).

---

## Technology Stack

- **Microsoft Power BI Desktop:** Interactive report design, slicers, conditional formatting, and visual storytelling.
- **Power Query (M):** Data ingestion, type casting, null handling, and category translation merging.
- **DAX (Data Analysis Expressions):** Time intelligence, measure branching, virtual relationships (`TREATAS`), and calculated tables for RFM segmentation.
- **Dimensional Data Modeling:** Star/snowflake hybrid schema with single-direction filtering.

---

## Data Model & Architecture

The semantic model separates **order-level** facts (`FactOrders`, `FactPayments`, `FactReviews`) from **order-item-level** facts (`FactOrderItems`), linked to conformed dimensions (`DimCustomers`, `DimProducts`, `DimProductCategory`, `DimSellers`, `DimGeolocation`, `Date`). Disconnected analytical tables (`Customer_RFM`, `PurchaseFrequency`) support lifetime segmentation and frequency distribution without polluting transactional filter paths.

![Data Model](screenshots/05_Data_Model.PNG)

For full table schemas, key relationships, and cleaning notes, see [Data_Model_and_Cleaning.md](documentation/Data_Model_and_Cleaning.md) and [Data_Dictionary.md](documentation/Data_Dictionary.md).

---

## Dashboard Pages & Visuals

### 1. Executive Summary
Provides leadership with top-line marketplace health: **R$13.59M** gross item revenue, **99,441** total orders, **96,096** unique customers, monthly revenue trend (Jan 2017 – Aug 2018), revenue breakdown by order status (97.28% delivered), and a quarterly performance matrix with Average Order Value (R$136.68 overall).

![Executive Summary](screenshots/01_Executive_Summary.PNG)

### 2. Revenue & Product Deep-Dive
Analyzes product-level performance across **112,650 units sold**, **32,951 unique products**, **R$120.65** average selling price, and **71 active categories**. Includes Top 10 categories by revenue, month-over-month revenue growth (%), a category revenue contribution treemap, and a detailed Category Performance Matrix.

![Revenue & Product Deep-Dive](screenshots/02_Revenue_Product_Analysis.PNG)

### 3. Customer Behaviour & Retention Analysis
Evaluates customer loyalty and lifetime value: **2,997 repeat customers** (**3.12%** repeat purchase rate) vs. **93,099 one-time customers** (**96.88%**), **R$141.44** revenue per customer, and **1.03** average orders per customer. Features purchase frequency distribution, top states by customer count (led by São Paulo), and a 6-segment **RFM Customer Segmentation** table.

![Customer Behaviour & Retention Analysis](screenshots/03_Customer_Retention_Analysis.PNG)

### 4. Operations & Seller Performance Analysis
Monitors fulfillment SLAs and customer satisfaction: **12.50** average delivery days, **93.23%** on-time delivery rate, **R$22.82** average freight cost per order, and **4.09 / 5.00** average review score. Highlights monthly delivery trends, top 10 states with longest delivery times (led by Roraima at 29.34 days), rating comparison between on-time (4.29) and late (2.27) deliveries, and a seller performance summary (sellers with ≥ 20 orders).

![Operations & Seller Performance Analysis](screenshots/04_Operations_Seller_Performance.PNG)

---

## Key Performance Indicators

| Category | Metric | Value |
|---|---|---|
| **Revenue & Scale** | Gross Item Revenue | R$13,591,643.70 (~R$13.59M) |
| | Total Orders | 99,441 |
| | Unique Customers | 96,096 |
| | Units Sold | 112,650 |
| | Average Order Value (AOV) | R$136.68 |
| | Average Selling Price (ASP) | R$120.65 |
| **Retention & RFM** | Repeat Customers | 2,997 (3.12%) |
| | One-Time Customers | 93,099 (96.88%) |
| | Revenue per Customer | R$141.44 |
| | Average Orders per Customer | 1.03 |
| **Operations & CX** | Average Delivery Time | 12.50 days |
| | On-Time Delivery Rate | 93.23% |
| | Late Delivery Rate | 6.77% |
| | Average Freight Cost per Order | R$22.82 |
| | Average Review Score | 4.09 / 5.00 |
| | On-Time vs. Late Avg. Rating | 4.29 vs. 2.27 (2.02-pt gap) |

---

## Key Business Insights

1. **Acquisition-Heavy, Retention-Light Marketplace:** 96.88% of customers placed only 1 order, yielding a 3.12% repeat purchase rate.
2. **Concentrated Category & Geographic Footprint:** `health_beauty` (9.26%) and `watches_gifts` (8.87%) lead category revenue; São Paulo (SP) accounts for the largest customer base.
3. **Strong Association Between Late Delivery and Low Ratings:** Late deliveries (6.77% of orders) average a **2.27** review score compared to **4.29** for on-time deliveries—an observed **47.09% lower** average rating.
4. **Regional Logistics Disparities:** Northern and Northeastern states experience significantly longer delivery times, with Roraima (RR) averaging **29.34 days** versus the **12.50-day** national average.
5. **High-Value RFM Segments Are Small:** `Champions` (998 customers, R$328.37 avg. spend) and `Loyal Customers` (949 customers, R$197.50 avg. spend) represent ~2% of the base, while `At Risk` (1,050 customers, R$251.13 avg. spend) represents a high-value win-back opportunity.

---

## Actionable Recommendations

1. **Launch Post-Purchase Retention Campaigns:** Target first-time buyers within 30–60 days of delivery with category-relevant cross-sell offers to lift the 3.12% repeat rate.
2. **Prioritize "At Risk" RFM Win-Back:** Deploy targeted reactivation incentives to the 1,050 `At Risk` customers who historically averaged 2.08 orders and R$251.13 spend.
3. **Address Northern/Northeastern Delivery Bottlenecks:** Review carrier SLAs and regional fulfillment hubs serving RR, AP, AM, AL, and PA to reduce 20–29 day transit times.
4. **Proactive Late-Delivery Communication:** Flag at-risk shipments before the estimated delivery date to set expectations and mitigate the 2.02-point rating drop associated with late arrivals.

---

## Project Limitations

- **Historical & Static:** Data spans 2016–2018; beginning and ending months contain sparse activity.
- **Gross Item Revenue:** Reported revenue reflects item price (`FactOrderItems[price]`), not net profit, payment value, or recognized accounting revenue.
- **Association vs. Causation:** Lower review scores on late deliveries represent an observed statistical association, not proven causation.
- **Multi-Seller Attribution:** Orders containing items from multiple sellers share order-level delivery and review outcomes, preventing isolated seller-level blame.

---

## Repository Structure

```text
Olist-Ecommerce-PowerBI-Analytics/
├── README.md
├── LICENSE.md
├── .gitignore
├── dashboard/
│   ├── Olist_Ecommerce_Business_Analytics.pbix
│   └── Olist_Dashboard_Report.pdf
├── screenshots/
│   ├── 01_Executive_Summary.PNG
│   ├── 02_Revenue_Product_Analysis.PNG
│   ├── 03_Customer_Retention_Analysis.PNG
│   ├── 04_Operations_Seller_Performance.PNG
│   └── 05_Data_Model.PNG
└── documentation/
    ├── DAX_Measures.md
    ├── Business_Insights.md
    ├── Data_Model_and_Cleaning.md
    ├── Data_Dictionary.md
    └── Project_Methodology.md
```

---

## How to Open & Use

1. **View Without Power BI:**
   - Browse the embedded screenshots above, or open [Olist_Dashboard_Report.pdf](dashboard/Olist_Dashboard_Report.pdf).
2. **Open Interactive Report in Power BI Desktop:**
   - Download [Olist_Ecommerce_Business_Analytics.pbix](dashboard/Olist_Ecommerce_Business_Analytics.pbix) (~61 MB).
   - Open it using **Microsoft Power BI Desktop** (free download from Microsoft).

---

## Technical Documentation

- [DAX_Measures.md](documentation/DAX_Measures.md) — Verified and illustrative DAX formulas, filter context behavior, and core DAX concepts.
- [Business_Insights.md](documentation/Business_Insights.md) — Detailed findings, business implications, and prioritized recommendations.
- [Data_Model_and_Cleaning.md](documentation/Data_Model_and_Cleaning.md) — Schema design, granularity, keys, and Power Query transformations.
- [Data_Dictionary.md](documentation/Data_Dictionary.md) — Table-by-table column definitions, data types, and business meanings.
- [Project_Methodology.md](documentation/Project_Methodology.md) — End-to-end 15-stage analytical workflow and known limitations.

---

## License & Attribution

- **Original Dataset:** Brazilian E-Commerce Public Dataset by **Olist**, licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**.
- **Project Purpose:** Independent educational and portfolio demonstration by **Adhiraj Singh Chauhan**. Not affiliated with or endorsed by Olist.
- See [LICENSE.md](LICENSE.md) for full licensing terms and attribution details.
