# 📊 Retail Sales & Profitability Analysis (Superstore Dataset)

## 1. Business Problem
A national retail chain generated **$2.30M in total revenue** across 9,994 orders, yet overall net profitability remained suppressed at **12.47% ($286.4K)**, with nearly **1 in 5 orders (18.7%) losing money**. 

**Objective:** Identify the exact product sub-categories, geographic regions, and discounting thresholds driving net operating losses, and formulate data-backed pricing guardrails to recover bottom-line margin.

---

## 2. Dataset & Methodology
* **Dataset:** Sample Superstore Retail Dataset (`9,994 rows`, `21 original columns` covering Orders, Customers, Geography, Product Categories, Sales, Quantity, Discount, and Profit).
* **Data Cleaning & Feature Engineering (Google Sheets / Excel):**
  * Audited for duplicates, standardized `Order Date` and `Ship Date` (`YYYY-MM-DD`), and validated numeric integrity across financial columns.
  * Engineered four analytical features: `Shipping_Days`, `Profit_Margin_%`, `Discount_Tier`, and `Order_Year_Month`.
* **Exploratory & Statistical Analysis (Pivot Tables & Python):**
  * Segmented profitability across Regions, States, Categories, and Customer Segments.
  * Evaluated discount elasticity and quantified the exact discount break-even threshold.
* **Interactive Visualization (Looker Studio / Google Sheets):**
  * Built an executive dashboard with dynamic filters (`Year`, `Region`, `Segment`) tracking KPI scorecards, monthly seasonality, sub-category margins, and discount-vs-profit scatter distributions.

---

## 3. Key Analytical Findings

| Metric | Value | Business Context |
| :--- | :--- | :--- |
| **Total Revenue** | **$2,297,201** | Across 5,009 unique orders |
| **Total Net Profit** | **$286,397** | **12.47%** overall profit margin |
| **Loss-Making Orders** | **1,871 orders** | **18.72%** of all transactions lost money |
| **Worst Performing Sub-Category** | **Tables (-$17,725)** | Despite generating $206.9K in gross sales |
| **Critical Discount Threshold** | **> 20% Discount** | Orders above 20% discount flip net-negative |

1. **The >20% Discount Loss Cliff:** Orders with discounts between **0% and 20%** generate a healthy positive average margin (**+17.6%**). Once discounts exceed **20%**, average profit margin collapses to **-19.4%**, turning high-volume sales into net losses.
2. **Furniture Margin Drag:** While **Technology** ($145.4K profit, 17.4% margin) and **Office Supplies** ($122.5K profit, 17.0% margin) drive profitability, **Furniture** yields just **2.49% margin** ($18.4K profit) due to heavy losses in **Tables (-$17,725)** and **Bookcases (-$3,473)**.
3. **Regional Bottlenecks (Central Region):** The **West** ($108.4K profit) and **East** ($91.5K profit) lead performance, whereas the **Central Region** suffers from aggressive discounting (averaging **24.0%** vs. **10.9%** in the West), particularly in **Texas (-$25,729 loss)** and **Illinois (-$12,608 loss)**.
4. **Q4 Seasonality Spike:** Order volume and revenue surge by **~65% in November–December**, creating high shipping strain where expedited fulfillment erodes thin furniture margins.

---

## 4. Dashboard & Visuals

### Executive Profitability Dashboard
<img width="1492" height="1407" alt="IMG_0326" src="https://github.com/user-attachments/assets/3d07fddb-c5bc-40bc-b91e-6c94ad22287b" />



### Profit by Sub-Category & Discount Impact
<img width="3000" height="1800" alt="sub_category_profit" src="https://github.com/user-attachments/assets/03f36d4d-8fc7-41c3-8752-50d89f673755" />


<img width="2400" height="1500" alt="discount_threshold" src="https://github.com/user-attachments/assets/c54293fc-6f3c-4744-96ed-73c67f9164be" />


---

## 5. Strategic Recommendations
1. **Enforce a 20% Discount Cap on Furniture & Binders:** Implement approval guardrails preventing sales reps from applying >20% discounts on **Tables**, **Bookcases**, and **Binders**, which is projected to recover **$35K–$45K** in annual net profit.
2. **Restructure Central Region Promotional Strategy:** Audit discounting policies in **Texas** and **Illinois**, replacing flat 30%–50% markdowns with tiered volume rebates.
3. **Product Bundling for Bulky Items:** Bundle low-margin Furniture items with high-margin Technology accessories (**Phones**, **Copiers**, **Accessories**) to protect blended order profitability.
4. **Introduce Minimum Order Thresholds for Free Shipping:** Apply a minimum cart value on heavy Furniture orders to offset fulfillment costs.

---

## 6. How to Explore This Repository
* **`data/SampleSuperstore_Cleaned.xlsx`:** Download and open in Excel or Google Sheets to inspect all dynamic formulas (`SUMIFS`, `IFS`, `INDEX-MATCH`), calculated columns, and Pivot Tables.
* **`scripts/profitability_analysis.py`:** Run in Google Colab or any Python 3 environment to reproduce the statistical summary tables and high-resolution charts.

