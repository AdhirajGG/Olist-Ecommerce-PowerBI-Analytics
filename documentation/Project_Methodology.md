# Project Methodology

This document outlines the 15-stage analytical workflow used to build the **Olist E-Commerce Business Intelligence & Analytics Dashboard**.

---

## Analytical Workflow

1. **Business Requirement Definition:** Defined core stakeholder questions across executive revenue, product merchandising, customer retention, and logistics operations.
2. **Dataset Acquisition:** Sourced the 9-table Olist Brazilian E-Commerce Public Dataset from Kaggle.
3. **Data Exploration:** Profiled row counts, date ranges (2016–2018), missing values, and key relationships (discovering `customer_id` vs. `customer_unique_id`).
4. **Data Cleaning:** Standardized data types, handled null delivery timestamps for undelivered orders, and addressed missing product category names (`Unclassified`).
5. **Data Transformation:** Merged Portuguese category names with English translations in Power Query.
6. **Dimensional Modeling:** Designed a hybrid star/snowflake schema separating order-level facts (`FactOrders`, `FactPayments`, `FactReviews`) from item-level facts (`FactOrderItems`).
7. **Relationship Configuration:** Configured `1:*` single-direction relationships and built a dedicated `Date` dimension.
8. **KPI Development:** Standardized business definitions for Gross Item Revenue, AOV, ASP, Repeat Purchase Rate, and On-Time Delivery Rate.
9. **DAX Calculations:** Implemented measure branching, time intelligence (`Monthly Revenue Growth %`), `REMOVEFILTERS` for revenue share, and `TREATAS` for seller-level virtual relationships.
10. **Dashboard Design:** Built four focused report pages with consistent navigation, KPI cards, slicers, and conditional formatting.
11. **RFM Segmentation:** Created `Customer_RFM` to segment all 96,096 customers into 6 behavioral tiers.
12. **Operational Analytics:** Evaluated state-level delivery times, freight costs, and seller performance (≥ 20 orders).
13. **Validation:** Cross-checked KPIs across matrix totals, cards, and exported PDF/PNGs (e.g., verifying 93,099 one-time + 2,997 repeat = 96,096 total customers).
14. **Business Recommendations:** Translated findings into prioritized, actionable recommendations.
15. **Project Publishing:** Packaged `.pbix`, `.pdf`, screenshots, and technical documentation into a public GitHub portfolio repository.

---

## Known Analytical Limitations

- **Historical Dataset:** Data covers 2016–2018; it does not reflect current marketplace operations.
- **Sparse Boundary Months:** Beginning (2016) and ending (late 2018) months contain sparse activity, which can affect month-over-month growth rates.
- **Static RFM Snapshot:** `Customer_RFM` is a static historical snapshot; segment definitions are analytical choices rather than confirmed customer churn.
- **Seller Attribution:** Seller delivery and review measures associate order-level outcomes with participating sellers. Multi-seller orders prevent definitive attribution of delays to individual sellers.
- **Association vs. Causation:** Lower review scores on late deliveries represent an observed association, not proven causation.
- **Missing Data:** Unclassified categories and null delivery dates on canceled/unshipped orders affect specific subsets.
