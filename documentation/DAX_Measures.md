# DAX Measures & Analytical Logic

This document catalogs the DAX measures and calculated columns used in the **Olist E-Commerce Business Intelligence & Analytics Dashboard**.

> **Verification Note:** Because the `.pbix` `DataModel` is stored in Power BI's compressed binary format, exact internal DAX expressions could not be extracted programmatically without modifying the file. Measure names, outputs, and table locations observed directly in the dashboard screenshots and `05_Data_Model.PNG` are marked as **Verified**. Exact DAX syntax reconstructed from standard Power BI patterns is marked as **Illustrative (Requires Verification)**.

---

## 1. Core DAX Concepts Used

- **`CALCULATE`**: Evaluates an expression in a modified filter context.
- **`DIVIDE`**: Safe division that handles division-by-zero without returning `Infinity` or errors.
- **`DISTINCTCOUNT`**: Counts unique values in a column (essential for `customer_unique_id` and `order_id`).
- **`FILTER` / `VALUES`**: Iterates over a table or distinct column values to apply row-level conditions.
- **`REMOVEFILTERS`**: Clears filters from specified tables or columns (used for % of total / revenue share).
- **`TREATAS`**: Applies the result of a table expression as filters to columns from an unrelated table (virtual relationships).
- **`SWITCH`**: Evaluates an expression against a list of values (used for RFM segment classification).
- **`DATEDIFF`**: Computes the interval between two dates (used for delivery days and recency).
- **`PERCENTILEX.INC` / `ADDCOLUMNS`**: Used in dynamic/static RFM scoring over customer-level summarized tables.
- **Measure Branching**: Building complex KPIs on top of base measures (e.g., `Average Order Value` referencing `[Total Revenue]` and `[Total Orders]`).
- **Row Context vs. Filter Context & Context Transition**: Understanding how calculated columns operate in row context while `CALCULATE` transitions row context into an equivalent filter context.

---

## 2. Revenue & Sales Measures

### Total Revenue (Gross Item Revenue) — *Verified Output: R$ 13,591,643.70 (R$ 13.59M)*
- **Business Purpose:** Measures gross item-level sales value across all order items.
- **Illustrative DAX:**
  ```dax
  Total Revenue = SUM(FactOrderItems[price])
  ```
- **Filter Context:** Responds to `Date`, `DimProducts`, `DimProductCategory`, `DimCustomers`, `DimSellers`, and `FactOrders[order_status]`.
- **Limitation:** Represents gross item price only; excludes freight, payment installments, discounts, and accounting adjustments.

### Total Orders — *Verified Output: 99,441*
- **Business Purpose:** Counts distinct marketplace orders.
- **Illustrative DAX:**
  ```dax
  Total Orders = DISTINCTCOUNT(FactOrders[order_id])
  ```

### Average Order Value (AOV) — *Verified Output: R$ 136.68*
- **Business Purpose:** Measures average gross item revenue per order.
- **Illustrative DAX:**
  ```dax
  Average_Order_Value = DIVIDE([Total Revenue], [Total Orders], 0)
  ```

---

## 3. Product Performance Measures

### Units Sold — *Verified Output: 112,650*
- **Illustrative DAX:**
  ```dax
  Units Sold = COUNTROWS(FactOrderItems)
  ```

### Unique Products Sold — *Verified Output: 32,951*
- **Illustrative DAX:**
  ```dax
  Unique Products Sold = DISTINCTCOUNT(FactOrderItems[product_id])
  ```

### Average Selling Price (ASP) — *Verified Output: R$ 120.65*
- **Illustrative DAX:**
  ```dax
  Average_Selling_Price = DIVIDE([Total Revenue], [Units Sold], 0)
  ```

### Revenue Share (%) — *Verified Output: 100.00% Total (e.g., health_beauty 9.26%)*
- **Business Purpose:** Calculates each category's share of total gross item revenue.
- **Illustrative DAX:**
  ```dax
  Revenue Share = 
  DIVIDE(
      [Total Revenue],
      CALCULATE([Total Revenue], REMOVEFILTERS(DimProductCategory), REMOVEFILTERS(DimProducts)),
      0
  )
  ```

---

## 4. Time Intelligence

### Monthly Revenue Growth (%) — *Verified Visual: Feb 2017 – Aug 2018*
- **Business Purpose:** Tracks month-over-month percentage change in gross item revenue.
- **Illustrative DAX:**
  ```dax
  Monthly Revenue Growth % = 
  VAR CurrentMonthRev = [Total Revenue]
  VAR PrevMonthRev = CALCULATE([Total Revenue], DATEADD('Date'[Date], -1, MONTH))
  RETURN
  DIVIDE(CurrentMonthRev - PrevMonthRev, PrevMonthRev, BLANK())
  ```
- **Limitation:** Beginning (2016) and ending (Sep–Oct 2018) months have sparse data, which can produce extreme percentage swings if not filtered.

---

## 5. Customer Analytics

### Total Customers — *Verified Output: 96,096*
- **Business Purpose:** Counts unique individuals using `customer_unique_id` rather than order-level `customer_id`.
- **Illustrative DAX:**
  ```dax
  Total Customers = DISTINCTCOUNT(DimCustomers[customer_unique_id])
  ```

### Repeat Customers & Repeat Purchase Rate — *Verified Output: 2,997 (3.12%)*
- **Business Purpose:** Identifies customers who placed 2 or more orders.
- **Illustrative DAX:**
  ```dax
  Repeat Customers = 
  COUNTROWS(
      FILTER(
          VALUES(DimCustomers[customer_unique_id]),
          CALCULATE(DISTINCTCOUNT(FactOrders[order_id])) >= 2
      )
  )

  Repeat Purchase Rate = DIVIDE([Repeat Customers], [Total Customers], 0)
  ```

### Revenue per Customer & Orders per Customer — *Verified Output: R$ 141.44 | 1.03*
- **Illustrative DAX:**
  ```dax
  Revenue per Customer = DIVIDE([Total Revenue], [Total Customers], 0)
  Orders per Customer = DIVIDE([Total Orders], [Total Customers], 0)
  ```

---

## 6. RFM Segmentation

Observed in `05_Data_Model.PNG`, `Customer_RFM` is a calculated table containing `customer_unique_id`, `Customer_Segment`, `F_Score`, `Frequency`, and `M_Score`.
- **Verified Segments & Counts (Total = 96,096):**
  - `Inactive Customers`: 37,269 (38.78%)
  - `Recent Customers`: 37,238 (38.75%)
  - `Other Customers`: 18,592 (19.35%)
  - `At Risk`: 1,050 (1.09%)
  - `Champions`: 998 (1.04%)
  - `Loyal Customers`: 949 (0.99%)
- **Logic:** Uses `ADDCOLUMNS` / `SUMMARIZE` over `DimCustomers[customer_unique_id]` to compute Recency (days since last order), Frequency (distinct orders), and Monetary (total spend), scores them, and assigns segments via `SWITCH(TRUE(), ...)`.

---

## 7. Delivery Performance & Freight Analysis

### Avg. Delivery Days — *Verified Output: 12.50 days*
- **Illustrative DAX:**
  ```dax
  Avg. Delivery Days = AVERAGE(FactOrders[Delivery_Days])
  ```
  *(Where `Delivery_Days` is a calculated column: `DATEDIFF(FactOrders[order_purchase_timestamp], FactOrders[order_delivered_customer_date], DAY)`)*

### On-Time Delivery Rate & Late Delivery Rate — *Verified Output: 93.23% | 6.77%*
- **Illustrative DAX:**
  ```dax
  On_Time_Delivery_Rate = 
  DIVIDE(
      CALCULATE(COUNTROWS(FactOrders), FactOrders[Delivery_Performance] = "On Time"),
      CALCULATE(COUNTROWS(FactOrders), NOT(ISBLANK(FactOrders[Delivery_Performance]))),
      0
  )
  ```

### Avg. Freight Cost per Order — *Verified Output: R$ 22.82*
- **Illustrative DAX:**
  ```dax
  Avg. Freight Cost per Order = DIVIDE(SUM(FactOrderItems[freight_value]), [Total Orders], 0)
  ```

---

## 8. Seller Performance & Virtual Relationships

- **Observed in `04_Operations_Seller_Performance.PNG`:** Seller Performance Summary (filtered to sellers with `≥ 20 orders`) displays `Orders`, `Avg. Days` (12.57), `On Time %` (93.23%), `Avg. Freight` (R$ 22.12), and `Rating` (4.11).
- **Virtual Relationship (`TREATAS`):** Because `DimSellers` filters `FactOrderItems` (item-level) while delivery and review metrics live on `FactOrders` and `FactReviews` (order-level), `TREATAS` is used to propagate `FactOrderItems[order_id]` to `FactOrders[order_id]` when evaluating seller-level delivery or review metrics.

---

## 9. Customer Satisfaction

### Avg. Review Score — *Verified Output: 4.09 (On Time: 4.29 | Late: 2.27)*
- **Illustrative DAX:**
  ```dax
  Avg. Review Score = AVERAGE(FactReviews[review_score])
  ```
