# E-Commerce Dashboard (Excel / Power Query / Power Pivot)

An interactive e-commerce dashboard built in Excel using a star-schema data model, DAX measures, and dynamic slicers.

## 📊 Dashboard Overview

![E-Commerce Dashboard]

The `Dashboards` contains:
* **Quarterly orders (`What are the total orders in each quarters?`)** and **quarterly revenue (`Revenue in each quarters`)** placed on separate cards for clearer scaling and filtering stability.
* **SLA rates by product category (`What are the SLA Category rates by product types?`)** shown as a 100% stacked bar chart (`Late Deliveries`, `Normal Deliveries`, `Fast Deliveries`).
* **Discount-tier AOV breakdown (`Low-discounted items AOV` and `High-discounted items AOV`)** across regions (`East`, `North`, `South`, `West`), split at a `15%` discount threshold.
* **Interactive slicers:** `Year`, `Product Category`, `Region`, and `Payment Method` — with sheet protection (`Protect Sheet`) enabled on `Dashboards` so users can interact with slicers while keeping cells and charts locked against accidental edits or movement.

## 🧱 Data Model & Stack

* **Tools:** Microsoft Excel, **Power Query**, **Power Pivot (DAX)**, PivotTables & PivotCharts, Slicers.
* **Dataset:** `ecommerce_sales_analytics_5000.csv` (5,000 transaction rows, 12 columns: `order_id`, `order_date`, `customer_id`, `product_category`, `region`, `quantity`, `unit_price`, `discount`, `payment_method`, `delivery_days`, `customer_rating`, `revenue`).
* **Model structure:**
  * Fact and dimension tables (`fact_sales`, `Dim_date`, `Dim_category`, `Dim_region`, `Dim_payment`, `Dim_customer`) connected via one-to-many (`1:*`) relationships.
  * Discount-tier classification (`<= 15%` low vs. `> 15%` high discount) and delivery SLA buckets (`Fast`, `Normal`, `Late`).

## 💡 Key Highlights from the Sample Data

* Across all 5,000 rows, total revenue is **€5,109,775.74** and average order value (**AOV**) is **€1,021.96**.
* Higher-discount items (`> 15%`) make up **58%** (2,890 items) of the sample, while lower-discount items (`<= 15%`) make up **42%** (2,110 items).
* Delivery performance breaks down to **38%** late (`8+` days), **37%** normal (`4–7` days), and **25%** fast (`1–3` days).

## 🛠️ Visual Troubleshooting & Design Decisions

* **Separating quarterly views:** A combined (`Combo`) PivotChart tended to reset its secondary axis and chart series configuration when slicers changed, so orders and revenue were split into two independent charts.
* **PivotTable spacing and blank views:** Expanding row labels during multi-select caused physical overlap between closely placed PivotTables—separating the tables and leaving clean spacing resolved the blank/clipped views.

## ⚠️ Dataset Limitations

The source data is a **synthetic** dataset from Kaggle (one row per day from `2022-01-01` to `2035-09-09`, with dates after `2026` representing future/simulated timestamps) and does not show strong real-world causal relationships between variables. Treat this project primarily as practice in data modeling, DAX, visual troubleshooting, and dashboard design.
