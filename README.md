# E-Commerce Sales & Delivery Performance Dashboard

An Excel-based business intelligence and sales analytics project analyzing **5,000 e-commerce orders** across **989 unique customers**, **4 product categories**, **4 regions**, and **3 payment methods**. The workbook combines calculated fields, PivotTables, slicers, and visual charts to evaluate revenue, discount impact, monthly sales trends, order volume, and delivery timeliness.

---

## Key Highlights & Metrics

| Metric | Value |
| :--- | :--- |
| **Total Orders** | 5,000 |
| **Unique Customers** | 989 |
| **Total Units Sold** | 20,224 |
| **Gross Revenue** | $6,240,021.96 |
| **Total Discount Amount** | $1,130,246.08 |
| **Net Sales** | $5,109,775.88 |

### Breakdown Dimensions
* **Product Categories:** Electronics (1,777 orders; $1,829,899.26 net sales), Clothing (1,531 orders; $1,531,931.64 net sales), Home (969 orders; $982,083.97 net sales), Beauty (723 orders; $765,861.02 net sales)
* **Regions:** West ($1,345,582.24), North ($1,281,508.58), South ($1,246,640.81), East ($1,236,044.25)
* **Payment Methods:** Card (2,270 orders), COD (1,774 orders), Wallet (956 orders)
* **Delivery Status:** Delayed (2,358 orders), Standard (1,368 orders), Fast (1,274 orders)

---

## Workbook Structure

* **`in` (Raw & Calculated Dataset):** Contains 5,000 order records (`order_id`, `order_date`, `customer_id`, `product_category`, `region`, `quantity`, `unit_price`, `discount`, `payment_method`, `delivery_days`) along with formula-driven columns:
  * **Gross Revenue:** `quantity * unit_price`
  * **Discount Amount:** `Gross Revenue * discount`
  * **Net Sales:** `Gross Revenue - Discount Amount`
  * **Delivery Status:** Classified by `delivery_days` (`<= 3` days: *Fast*, `<= 6` days: *Standard*, `> 6` days: *Delayed*)
  * **Order Month:** Extracted from `order_date`
* **`Sheet1` (Regional Category Sales Pivot):** Net sales by `product_category` across `East`, `North`, `South`, and `West`.
* **`Sheet2` (Monthly Sales Trend Pivot):** Monthly net sales across `Card`, `COD`, and `Wallet` payment methods from January through December.
* **`Sheet3` (Volume Analysis Pivot):** Total unit quantity sold by `product_category`.
* **`Sheet4` (Delivery Performance Pivot):** Order counts by `region` and `Delivery status` (*Delayed*, *Fast*, *Standard*).
* **`dashboard`:** Visual summary housing the workbook's charts and slicer controls:
  * *Regional Category Sales*
  * *Volume Analysis*
  * *Delivery Performance*
  * *Monthly Sales Trend*

---

## How to Use

1. Clone or download the repository to your local machine.
2. Open `ecommerce project.xlsx` in **Microsoft Excel** (recommended for full support of PivotTables, slicers, and dynamic array functions such as `UNIQUE`).
3. Refresh PivotTables (**Data > Refresh All**) if you modify or append new order records in the `in` sheet.

---

## Potential Next Steps / Improvements

* Add KPI summary cards (Total Net Sales, Average Order Value, On-Time Delivery Rate, Discount %) directly onto the `dashboard` sheet.
* Investigate root causes behind the high share of *Delayed* deliveries (2,358 of 5,000 orders) across regions.
* Extend the analysis with customer cohort retention, repeat purchase rate, and category-level discount vs. margin optimization.
