# 🛒 Eniac E-Commerce Data Cleaning, Quality Assessment & Analytics Pipeline

> **A comprehensive data engineering and exploratory analytics project designed to clean, reconcile, and analyze 14.5 months of corrupted transaction data for Eniac (an Authorized Apple Reseller).**

---

## 📌 Project Overview

Real-world e-commerce data often suffers from formatting errors, missing relational keys, and pricing corruptions. This project transforms a raw, noisy relational dataset into a clean, structured analytical database powering executive-level revenue and discounting insights.

### 🔑 Key Achievements & Business Impact
* **Relational Integrity Re-established:** Reconciled data across `orders`, `orderlines`, and `products` tables, stripping orphan records and 1,363 orders referencing non-existent products.
* **Severe Pricing Corruption Resolved:** Handled severe multi-decimal string formatting errors in unit prices (`1.137.99`) and dropped `promo_price` following a **92.39% corruption rate audit**.
* **Automated Product Classification:** Built a text-parsing function (`assign_category`) to map **9,992 products** across **15 distinct business categories** (e.g., *Accessories*, *Apple Products*, *Memory/Storage*).
* **Revenue Reconciliation & Anomaly Removal:** Quantified logistical shipping costs (avg discrepancy: **€4.47**) and deployed Interquartile Range (**IQR**) outlier filtering ($Q1 - 1.5 \times IQR$ to $Q3 + 1.5 \times IQR$) to strip revenue anomalies.
* **Executive Strategic Insights:** Identified 437 days of revenue trends (**€7,978,675.60 total revenue**) and demonstrated that higher discount rates negatively correlate with order revenue.

---

## 📊 Dataset Schema & Metrics Summary

The cleaned relational schema consists of three primary tables stored in CSV format:

| Table Name | Output Row Count | Key Columns | Description & Cleaning Notes |
| :--- | :--- | :--- | :--- |
| `products_final.csv` | **9,992** rows | `sku`, `name`, `desc`, `price`, `in_stock`, `type` | String prices corrected; `promo_price` removed (92.39% corrupted). Imputed `desc` from `name` where missing. |
| `orders_final.csv` | **40,985** rows | `order_id`, `created_date`, `total_paid`, `state` | Filtered strictly for `Completed` orders. Missing `total_paid` rows (0.002%) dropped. |
| `orderlines_final.csv` | **53,231** rows | `id`, `id_order`, `product_id`, `product_quantity`, `sku`, `unit_price`, `date` | Fixed 36,169 double-decimal string format errors. |

---

## 🛠️ Data Quality & Cleaning Methodology

### 1. Data Type & Format Cleaning
* **String-to-Numeric Parsing:** Pricing columns in `orderlines` and `products` contained irregular double/triple decimal formats (e.g., `1.137.99` or numbers with $>2$ decimal points). Corrupted rows were detected using regex patterns (`\d+\.\d+\.\d+`) and cleaned to ensure numeric consistency.
* **Missing Value Imputation & Handling:** 
  * `orders.total_paid`: 5 null values (0.002%) were caused by pending state anomalies and removed.
  * `products.desc`: Missing product descriptions were backfilled directly from product `name`.
* **Corrupted Column Elimination:** The `promo_price` column in `products` exhibited a **92.39% corruption rate**, making it statistically unreliable for analysis; the feature was dropped.

### 2. Relational Integrity & Schema Assessment
* **Order Status Selection:** Filtered the database exclusively for orders in `Completed` status, eliminating abandoned shopping carts and cancelled transactions.
* **Unknown Product Exclusion:** Inner-joined `orderlines` with `products` on `sku`. Removed **1,363 orders** containing orphan product references to prevent reporting skewed revenues.

### 3. Revenue Reconciliation & Anomaly Filtering
* **Shipping Cost Attribution:** Reconciled line-item order values (`orderlines.unit_price * product_quantity`) against total order values (`orders.total_paid`). The baseline mean difference of **€4.47** was identified as baseline logistical shipping charges.
* **IQR Outlier Removal:** Applied Interquartile Range boundaries on financial variances (`difference = total_paid - unit_price_total`) to isolate system errors and extreme outliers:
  $$\text{Lower Bound} = Q1 - 1.5 \times \text{IQR}$$
  $$\text{Upper Bound} = Q3 + 1.5 \times \text{IQR}$$

---

## 🏷️ Feature Engineering: Product Categorization

Using custom string matching on lowercased product names and descriptions, products were categorized into 15 domain-specific business segments:

```text
Accessories             2,563
Apple Product           2,446
Memory/Storage          1,372
Open Box                1,185
Office & Productivity     817
Other                     693
Repair                    317
Audio                     228
Camera & Accessories      143
Server & Network           95
Wearable                   43
Spare Parts                39
Backpack                   38
Software                   12
Aftermarket                 1
