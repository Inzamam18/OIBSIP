# Level 1 · Task 1: Exploratory Data Analysis (EDA) on Retail Sales Data

> **Live Interactive Dashboard:** https://inzamam18.github.io/OIBSIP/DataAnalytics-Level1_Task1-Retail_Sales_EDA/  
> **Jupyter Notebook:** [DataAnalytics-Level1_Task1-Retail_Sales_EDA.ipynb](DataAnalytics-Level1_Task1-Retail_Sales_EDA.ipynb) | **Interactive Render:** [nbviewer](https://nbviewer.org/github/Inzamam18/OIBSIP/blob/main/DataAnalytics-Level1_Task1-Retail_Sales_EDA/DataAnalytics-Level1_Task1-Retail_Sales_EDA.ipynb)

---

## 1. Objective
Perform a thorough Exploratory Data Analysis (EDA) on a real-world retail sales dataset (`99,457` transactions across 10 Istanbul shopping malls from Jan 2021 to Mar 2023) to uncover revenue drivers, seasonal patterns, customer demographic behavior, product category dynamics, and actionable business recommendations.

---

## 2. Tools & Tech Stack
* **Python 3.13** — Core analysis environment
* **pandas & numpy** — Data ingestion, schema validation, aggregations, and descriptive statistics
* **matplotlib & seaborn** — Publication-grade time series, demographic, product, correlation, and multi-dimensional visualisations
* **Jupyter Notebook (`nbconvert`)** — Reproducible literate analysis with written observations after every chart
* **HTML / CSS / JavaScript + Chart.js** — Interactive front-end dashboard for live filtering (`Year`, `Gender`, `Shopping Mall`)

---

## 3. Steps Performed
1. **Data Loading & Schema Validation:** Verified `99,457 × 10` shape, data types, `0` nulls, and `0` duplicates; discovered that raw `price` equals `quantity × unit_price` (line-item total revenue) and separated `unit_price` and `total_revenue`.
2. **Descriptive Statistics:** Computed `mean`, `median`, `mode`, `std`, quartiles, and skewness for `age`, `quantity`, `unit_price`, and `total_revenue`.
3. **Time Series Analysis:** Aggregated monthly (`2021-01` to `2023-03`) and quarterly (`2021Q1` to `2023Q1`) revenue trends with partial-period annotations.
4. **Customer Demographics:** Analyzed continuous age distribution, 5 age brackets (`18–25` to `56–69`), and gender breakdown across volume, revenue, and Average Order Value (AOV).
5. **Product & Category Analysis:** Ranked all `8` product categories by revenue and the **Top 10 Best-Selling Product Lines (Category × Mall)** by units sold.
6. **Correlation Heatmap:** Computed Pearson correlation matrix across `age`, `quantity`, `unit_price`, and `total_revenue`.
7. **Deep-Dive Non-Obvious Visualisations:** Built a **Volume vs. Revenue Paradox** bubble chart, **Mall Revenue vs. AOV** paired chart, **Gender Share across Categories**, and **Payment Method** breakdown.
8. **Business Recommendations:** Formulated 4 quantified, actionable recommendations grounded in observed metrics.

---

## 4. Key Visualisations & Findings

### Time Series Trends (Monthly & Quarterly)
![Monthly and Quarterly Retail Revenue Trends](assets/01_time_series_trends.png)
* Complete-month revenue averages **`$2.61M/month`** (`$31.32M` in 2021, `$31.37M` in 2022), peaking in **July** (`$2.80M` / `$2.75M`) and **October** (`$2.78M` / `$2.76M`), with recurring **February** dips (`$2.36M` / `$2.32M`). `2023-03` and `2023Q1` reflect a partial period ending March 8, 2023.

### Customer Demographics
![Customer Demographics](assets/02_customer_demographics.png)
* **Female shoppers** generate **59.81%** of transactions (`$40.93M`) vs. **40.19% Male** (`$27.62M`), with near-identical AOV (`$688.14` vs. `$690.92`). Customer age spans `18–69` evenly (`mean = 43.43`, `std = 14.99`), with `36–45` posting the highest AOV (`$699.92`).

### Product Category Revenue & Top 10 Best-Selling Lines
![Product Category Revenue and Top 10 Product Lines](assets/03_product_category_analysis.png)
* **Clothing (`$31.08M`, 45.3%)**, **Shoes (`$18.14M`, 26.5%)**, and **Technology (`$15.77M`, 23.0%)** account for **94.8% (`$64.98M`)** of total revenue from `49.8%` of transactions.

### Correlation Matrix Heatmap
![Correlation Matrix Heatmap](assets/04_correlation_heatmap.png)
* **`unit_price` (`r = 0.850`)** drives transaction revenue **2.4× more strongly** than `quantity` (`r = 0.345`), while `age` is completely uncorrelated (`r = 0.002`).

### Non-Obvious Insights: Volume vs. Revenue Paradox, Mall AOV & Gender/Payment Mix
![Volume vs Revenue Paradox and Mall AOV](assets/05_volume_paradox_and_malls.png)
![Gender Share Across Categories and Payment Method](assets/06_gender_and_payment_mix.png)
* **Volume vs. Revenue Paradox:** `Cosmetics` and `Food & Beverage` drive **30.0% of all units sold** yet only **3.04% of revenue**.
* **Mall Concentration vs. AOV:** Top 3 malls (`Mall of Istanbul`, `Kanyon`, `Metrocity`) capture **55.2%** of revenue, while `Emaar Square Mall` records the **highest AOV (`$704.72`)** despite the smallest transaction volume.
* **Uniform Female Majority & Cash Share:** Female buyers represent `58.3%–60.4%` across *every* category (including `Technology`), and **Cash** remains #1 at **44.7%** (`$30.71M`).

---

## 5. Outcome & Actionable Recommendations
1. **Cross-Category Receipt Bundling:** Convert high-traffic `Food & Beverage` and `Cosmetics` shoppers into `Clothing` / `Shoes` / `Technology` buyers via receipt-triggered upgrade vouchers.
2. **Flagship Stock & Emaar Square Acquisition:** Prioritize high-ticket inventory in the Top 3 malls for Q3/October peaks and run targeted customer acquisition at `Emaar Square Mall` to scale its `$704.72` AOV.
3. **February Pre-Spring Campaign:** Launch winter-refresh and Valentine's gifting promotions to lift the recurring February revenue trough (`~12%` below monthly average).
4. **Digital Loyalty Conversion:** Incentivize card payments with instant checkout loyalty perks to capture repeat-customer tracking from the `44.7%` Cash segment.
