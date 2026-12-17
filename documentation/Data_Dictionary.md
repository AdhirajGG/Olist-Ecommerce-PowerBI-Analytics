# Data Dictionary

This dictionary documents the tables and key fields observed in `05_Data_Model.PNG`, separating original dataset fields from calculated columns and DAX measures.

---

## 1. Original Dataset Fields

### `FactOrders`
| Column | Data Type | Key | Business Meaning |
|---|---|---|---|
| `order_id` | Text | PK | Unique order identifier. |
| `customer_id` | Text | FK | Order-level customer key linking to `DimCustomers`. |
| `order_status` | Text | — | Order status (`delivered`, `shipped`, `canceled`, etc.). |
| `order_purchase_timestamp` | DateTime | — | Timestamp when the order was placed. |
| `order_approved_at` | DateTime | — | Timestamp when payment was approved. |
| `order_delivered_carrier_date` | DateTime | — | Timestamp when handed to logistics carrier. |
| `order_delivered_customer_date` | DateTime | — | Timestamp when delivered to customer. |
| `order_estimated_delivery_date` | DateTime | — | Promised delivery date shown at checkout. |

### `FactOrderItems`
| Column | Data Type | Key | Business Meaning |
|---|---|---|---|
| `order_id` | Text | FK | Links item to `FactOrders`. |
| `order_item_id` | Whole Number | — | Sequential item number within an order. |
| `product_id` | Text | FK | Links item to `DimProducts`. |
| `seller_id` | Text | FK | Links item to `DimSellers`. |
| `shipping_limit_date` | DateTime | — | Seller shipping deadline. |
| `price` | Decimal | — | Item selling price (R$). |
| `freight_value` | Decimal | — | Item shipping/freight cost (R$). |

### `FactPayments`
| Column | Data Type | Key | Business Meaning |
|---|---|---|---|
| `order_id` | Text | FK | Links payment to `FactOrders`. |
| `payment_sequential` | Whole Number | — | Sequence number for split payments. |
| `payment_type` | Text | — | Method (`credit_card`, `boleto`, `voucher`, `debit_card`). |
| `payment_installments` | Whole Number | — | Number of installments chosen. |
| `payment_value` | Decimal | — | Total payment amount (R$). |

### `FactReviews`
| Column | Data Type | Key | Business Meaning |
|---|---|---|---|
| `review_id` | Text | PK | Unique review identifier. |
| `order_id` | Text | FK | Links review to `FactOrders`. |
| `review_score` | Whole Number | — | Customer rating from 1 to 5. |
| `review_comment_title` | Text | — | Optional review title. |
| `review_comment_message` | Text | — | Optional review text. |
| `review_creation_date` | DateTime | — | Date survey was sent. |
| `review_answer_timestamp` | DateTime | — | Timestamp when customer submitted review. |

### `DimCustomers`
| Column | Data Type | Key | Business Meaning |
|---|---|---|---|
| `customer_id` | Text | PK | Order-level customer key. |
| `customer_unique_id` | Text | — | True unique individual customer identifier. |
| `customer_zip_code_prefix` | Whole Number | FK | 5-digit zip prefix. |
| `customer_city` | Text | — | Customer city. |
| `customer_state` | Text | — | 2-letter Brazilian state code (e.g., `SP`, `RJ`). |

### `DimProducts` & `DimProductCategory`
| Table | Column | Data Type | Key | Business Meaning |
|---|---|---|---|---|
| `DimProducts` | `product_id` | Text | PK | Unique product identifier. |
| `DimProducts` | `product_category_name` | Text | FK | Portuguese category name. |
| `DimProducts` | `product_weight_g`, `product_length_cm`, `product_height_cm`, `product_width_cm` | Whole Number | — | Physical package dimensions. |
| `DimProductCategory` | `product_category_name_english` | Text | — | English translation of category name. |

### `DimSellers` & `DimGeolocation`
| Table | Column | Data Type | Key | Business Meaning |
|---|---|---|---|---|
| `DimSellers` | `seller_id` | Text | PK | Unique seller identifier. |
| `DimSellers` | `seller_city`, `seller_state`, `seller_zip_code_prefix` | Text / Number | — | Seller location attributes. |
| `DimGeolocation` | `geolocation_zip_code_prefix`, `geolocation_lat`, `geolocation_lng`, `geolocation_city`, `geolocation_state` | Number / Text | — | Geographic coordinates by zip prefix. |

---

## 2. Calculated Columns & Analytical Tables

| Table | Field | Type | Business Meaning |
|---|---|---|---|
| `FactOrders` | `Delivery_Days` | Calculated Column | Actual days from purchase to customer delivery. |
| `FactOrders` | `Estimated_Delivery_Days` | Calculated Column | Promised days from purchase to estimated delivery. |
| `FactOrders` | `Delivery_Delay_Days` | Calculated Column | Difference between actual and estimated delivery dates. |
| `FactOrders` | `Delivery_Performance` | Calculated Column | Classification (`On Time` vs. `Late`). |
| `DimProducts` | `Category_Display` | Calculated Column | English category name or `Unclassified`. |
| `Date` | `Date`, `Year`, `Quarter`, `Month`, `MonthNumber` | Calculated Table | Calendar dimension for time intelligence. |
| `Customer_RFM` | `customer_unique_id`, `Frequency`, `F_Score`, `M_Score`, `Customer_Segment` | Calculated Table | Lifetime RFM segmentation table. |
| `PurchaseFrequency` | `Frequency`, `SortOrder` | Helper Table | Controls sorting of purchase frequency buckets (`1 Order` to `4+ Orders`). |
