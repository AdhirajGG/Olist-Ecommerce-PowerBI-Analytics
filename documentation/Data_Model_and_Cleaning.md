# Data Model & Cleaning Documentation

## 1. Dimensional Schema Overview

The Power BI semantic model follows a **hybrid star/snowflake schema** designed to separate order-level facts from order-item-level facts while maintaining clean, single-direction filter propagation.

![Data Model](../screenshots/05_Data_Model.PNG)

---

## 2. Fact & Dimension Tables

### Fact Tables
| Table | Granularity | Description |
|---|---|---|
| `FactOrders` | 1 row per `order_id` | Order lifecycle timestamps, status, and delivery SLA columns (`Delivery_Days`, `Delivery_Delay_Days`, `Delivery_Performance`, `Estimated_Delivery_Days`). |
| `FactOrderItems` | 1 row per `(order_id, order_item_id)` | Line-item pricing (`price`), `freight_value`, `product_id`, `seller_id`, and `shipping_limit_date`. |
| `FactPayments` | 1 row per `(order_id, payment_sequential)` | Payment method (`payment_type`), `payment_installments`, and `payment_value`. |
| `FactReviews` | 1 row per `review_id` | Customer review scores (`review_score`), titles, comments, and timestamps. |

### Dimension & Helper Tables
| Table | Granularity | Description |
|---|---|---|
| `DimCustomers` | 1 row per `customer_id` | Links order-level `customer_id` to `customer_unique_id`, city, state, and zip prefix. |
| `DimProducts` | 1 row per `product_id` | Product attributes, dimensions, weight, and `Category_Display`. |
| `DimProductCategory` | 1 row per `product_category_name` | Portuguese-to-English category translation (`product_category_name_english`). |
| `DimSellers` | 1 row per `seller_id` | Seller location (`seller_city`, `seller_state`, `seller_zip_code_prefix`). |
| `DimGeolocation` | Zip code prefix level | Latitude, longitude, city, and state reference. |
| `Date` | 1 row per calendar day | Calendar table (`Date`, `Year`, `Quarter`, `Month`, `MonthNumber`). |
| `Customer_RFM` | 1 row per `customer_unique_id` | Disconnected calculated table for lifetime RFM segmentation. |
| `PurchaseFrequency` | 1 row per frequency bucket | Disconnected helper table (`Frequency`, `SortOrder`) for purchase frequency visuals. |

---

## 3. Key Modeling Decisions

- **Why `customer_unique_id` is used instead of `customer_id`:** In the Olist dataset, a new `customer_id` is generated for every order. Using `customer_id` would count repeat buyers as new customers. `customer_unique_id` uniquely identifies an individual across multiple orders.
- **Order-Level vs. Order-Item-Level Granularity:** `FactOrders` is at the order grain, whereas `FactOrderItems` is at the item grain. Keeping them separate prevents double-counting order-level metrics (like delivery days or review scores) when summing item-level `price`.
- **Single-Direction Filtering & Avoiding Bidirectional Relationships:** Relationships use `1:*` (one-to-many) with single-direction cross-filtering to prevent ambiguous filter paths and performance degradation.
- **Virtual Relationships (`TREATAS`):** Where item-level dimensions (e.g., `DimSellers`) need to evaluate order-level metrics (`FactOrders`, `FactReviews`), `TREATAS` is used in DAX rather than enabling bidirectional relationships.

---

## 4. Data Cleaning & Transformations (Power Query)

- **Data Type Standardization:** Dates/timestamps cast to Date/DateTime; prices, freight, and dimensions cast to Decimal/Whole Number.
- **Product Category Translation:** `DimProducts` links to `DimProductCategory` to surface English category names (`Category_Display`), with missing/unmapped categories labeled `Unclassified`.
- **Missing Value Handling:** Unapproved or undelivered orders naturally contain null delivery timestamps; delivery KPIs filter out blank delivery dates to avoid skewing averages.
