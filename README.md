# Exploratory Data Analysis (EDA) on Retail Sales Data

A comprehensive Exploratory Data Analysis (EDA) of **99,457 retail transactions** across 10 Istanbul shopping malls (January 1, 2021 – March 8, 2023), uncovering revenue drivers, seasonal trends, customer demographics, product category dynamics, and actionable business recommendations.

---

## Project Structure

```text
.
├── data/
│   └── customer_shopping_data.csv   # 99,457 retail transactions (10 columns, 0 nulls)
├── retail_sales_eda.ipynb           # Fully executed Jupyter Notebook with charts & observations
├── requirements.txt                 # Python dependencies
├── .gitignore
└── README.md
```

---

## Tech Stack

* **Language:** Python 3.13
* **Data Manipulation:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`
* **Environment:** Jupyter Notebook (`nbconvert`, `ipykernel`)

---

## Dataset Overview

* **Source:** Kaggle *Customer Shopping Dataset — Retail Sales Data* (via [`gokcengiz/Shopping-data-analysis`](https://github.com/gokcengiz/Shopping-data-analysis))
* **Scale:** `99,457` unique transactions (`0` missing values, `0` duplicates)
* **Date Range:** `2021-01-01` to `2023-03-08`
* **Features:** `invoice_no`, `customer_id`, `gender`, `age`, `category` (8 categories), `quantity`, `price` (line-item revenue), `payment_method` (3 methods), `invoice_date`, and `shopping_mall` (10 malls)

> **Schema Note:** In the raw dataset, `price` already equals `quantity × unit_price` (each category has a single fixed unit price, from `$5.23` for Food & Beverage to `$1,050.00` for Technology). The notebook explicitly separates `unit_price` and `total_revenue` so revenue is never double-counted.

---

## Analysis Checklist & Key Findings

1. **Initial Inspection & Schema Validation**
   * Confirmed `99,457 × 10` shape, clean dtypes, `0` nulls, and `0` duplicate invoices/customers.
2. **Descriptive Statistics**
   * `age`: mean `43.43`, median `43.00`, mode `37`, std `14.99` (range `18–69`).
   * `quantity`: mean `3.00`, median `3.00`, mode `3`, std `1.41` (range `1–5`).
   * `total_revenue`: mean `$689.26`, median `$203.30`, mode `$600.16`, std `$941.18` (right-skewed up to `$5,250.00`).
3. **Time Series Analysis (Monthly & Quarterly Line Charts)**
   * Complete-month revenue averages **`$2.61M/month`** (`$31.32M` in 2021 and `$31.37M` in 2022), with recurring peaks in **July** (`$2.80M` in 2021, `$2.75M` in 2022) and **October** (`$2.78M` in 2021, `$2.76M` in 2022), and recurring dips in **February** (`$2.36M` / `$2.32M`).
   * Q3 is the strongest full quarter in both years (`$7.97M`). `2023-03` and `2023Q1` reflect a partial period ending March 8, 2023.
4. **Customer Demographics**
   * **Female shoppers** generate **59.81%** of transactions (`$40.93M`) vs. **40.19% Male** (`$27.62M`), while Average Order Value (AOV) is nearly identical (`$688.14` vs. `$690.92`).
   * Age is evenly spread across `18–69`, with `36–45` posting the highest AOV (`$699.92`).
5. **Product & Category Analysis**
   * **Clothing (`$31.08M`, 45.33%)**, **Shoes (`$18.14M`, 26.46%)**, and **Technology (`$15.77M`, 23.01%)** account for **94.80% of total revenue (`$64.98M` / `$68.55M`)** from `49.79%` of transactions.
   * Ranked the **Top 10 Best-Selling Product Lines (Category × Mall)** by units sold, led by `Clothing — Mall of Istanbul` (`20,813` units, `$6.25M`) and `Clothing — Kanyon` (`20,513` units, `$6.16M`).
6. **Correlation Matrix Heatmap**
   * `unit_price` has a strong positive correlation with `total_revenue` (**`r = 0.850`**), more than `2.4×` stronger than `quantity` (`r = 0.345`), while `age` is independent (`r = 0.002`).
7. **Additional Deep-Dive Insights**
   * **Volume vs. Revenue Paradox:** `Cosmetics` (`45,465` units) and `Food & Beverage` (`44,277` units) drive `30.0%` of units sold yet only `3.04%` of revenue.
   * **Mall Revenue vs. AOV:** Top 3 malls (`Mall of Istanbul`, `Kanyon`, `Metrocity`) capture `55.15%` of revenue (`$37.81M`), whereas `Emaar Square Mall` achieves the highest AOV (`$704.72`) despite having the lowest transaction count (`4,811`).
   * **Gender & Payment Mix:** Female shoppers represent `58.3%–60.4%` of buyers across *every* category (including `Technology` at `59.7%`), and **Cash** leads payment share at `44.7%` (`$30.71M`).

---

## Business Recommendations

1. **Cross-Category Receipt Bundling:** Convert high-frequency `Food & Beverage` and `Cosmetics` buyers (`30.0%` of units sold) into `Clothing` / `Shoes` / `Technology` buyers via receipt-triggered vouchers.
2. **Flagship Inventory & Emaar Square Traffic Growth:** Prioritize `Technology` and `Shoes` stock at the top 3 malls during Q3/October peaks, and run targeted acquisition campaigns at `Emaar Square Mall` to scale its `$704.72` AOV.
3. **February Pre-Spring Campaign:** Launch targeted winter-clearance and Valentine's gifting promotions in `Clothing`, `Shoes`, and `Cosmetics` to lift the recurring February dip (`~12%` below monthly average).
4. **Digital Payment & Loyalty Capture:** Incentivize Credit/Debit Card adoption with instant loyalty perks to capture customer retention data from the `44.7%` Cash transaction segment.

---

## How to Run Locally

```bash
git clone https://github.com/Inzamam18/EDA.git
cd EDA
pip install -r requirements.txt
jupyter notebook retail_sales_eda.ipynb
```
