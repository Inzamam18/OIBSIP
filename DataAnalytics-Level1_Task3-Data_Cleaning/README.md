# Level 1 · Task 3: Cleaning Data — Global Tech Layoffs Dataset

> **Live Interactive Dashboard:** https://inzamam18.github.io/OIBSIP/DataAnalytics-Level1_Task3-Data_Cleaning/  
> **Jupyter Notebook:** [DataAnalytics-Level1_Task3-Data_Cleaning.ipynb](DataAnalytics-Level1_Task3-Data_Cleaning.ipynb) | **Interactive Render:** [nbviewer](https://nbviewer.org/github/Inzamam18/OIBSIP/blob/main/DataAnalytics-Level1_Task3-Data_Cleaning/DataAnalytics-Level1_Task3-Data_Cleaning.ipynb)  
> **Cleaned Dataset CSV:** [data/layoffs_cleaned.csv](data/layoffs_cleaned.csv)

---

## 1. Objective
Demonstrate systematic, production-grade data cleaning on a deliberately messy real-world dataset (`data/layoffs_raw.csv`, `2,361` rows × `9` columns) by resolving missing values, duplicate records, formatting inconsistencies, numeric outliers, and incorrect data types — documenting every decision — and exporting an analysis-ready CSV (`data/layoffs_cleaned.csv`).

---

## 2. Tools & Tech Stack
* **Python 3.13**
* **pandas & numpy** — Data quality auditing, deduplication, standardisation, group-wise median imputation, IQR/Z-score outlier analysis, and dtype enforcement
* **matplotlib & seaborn** — Missingness audits, standardisation summaries, IQR vs. raw boxplots, and before/after visual scorecards
* **Jupyter Notebook (`nbconvert`)** — Reproducible literate workflow with justified Markdown cells
* **HTML / CSS / JavaScript + Chart.js** — Live Before-vs-After Data Quality Scorecard & Interactive Dashboard

---

## 3. Steps Performed
1. **Initial Data Quality Report:** Audited shape (`2,361 × 9`), null counts (`1,745` cells across `6` columns), exact duplicates (`5`), whitespace defects (`11`), inconsistent labels (`Crypto` variants & `United States.`), and dtype mismatches (`7/9` core columns).
2. **Duplicate Removal:** Identified and removed **`5` exact duplicate rows** (`Casper`, `Cazoo`, `Hibob`, `Wildlife Studios`, `Yahoo`), reducing `2,361 → 2,356` rows, and verified `0` hidden duplicates post-standardisation.
3. **Standardisation:** Trimmed whitespace across all string columns, unified `'Crypto Currency'` & `'CryptoCurrency'` → `'Crypto'` (`102` records), removed trailing dot in `'United States.'` → `'United States'` (`1,543` records), and parsed `date` strings to `datetime64`.
4. **Missing Data Handling (Justified Per Column):**
   * `date` (`1` null — `Blackbaud` lacking all metrics): **Row deletion**
   * Rows missing *both* `total_laid_off` and `percentage_laid_off` (`361` rows): **Row deletion**
   * `industry` (`4` nulls): **Company-level deterministic lookup** (`Airbnb → Travel`, `Juul → Consumer`, `Carvana → Transportation`) + `'Unknown'` (`Bally's Interactive`)
   * `stage` (`5` nulls): Explicit **`'Unknown'`** label
   * `total_laid_off` (`378` partial nulls): **Industry-grouped median imputation**
   * `percentage_laid_off` (`423` partial nulls) & `funds_raised_millions` (`164` nulls): **Stage-grouped median imputation**
5. **Outlier Detection (IQR & Z-Score):** Identified `254` IQR outliers in `total_laid_off` (`> 296.88`, e.g., Google `12,000`, Meta `11,000`) and `215` in `funds_raised_millions` (`> $938M`). Retained real macro events with boolean flags (`is_outlier_layoffs`, `is_outlier_funding`) and created IQR-winsorized companion columns (`total_laid_off_capped`, `funds_raised_millions_capped`).
6. **Data Type Correction:** Enforced `string`, `datetime64`, `int64`, `float64`, and `bool` across all `13` columns (`100%` dtype accuracy).
7. **Before vs. After Summary & Export:** Verified `0` nulls, `0` duplicates, `0` formatting anomalies across `1,994` clean rows and exported `data/layoffs_cleaned.csv`.

---

## 4. Key Visualisations & Before vs. After Summary

### Initial Missing Data Audit
![Missing Values Audit](assets/01_missing_data_audit.png)

### Standardisation & Deduplication Impact
![Standardisation Audit](assets/02_standardisation_audit.png)

### Outlier Detection (Raw vs. IQR-Winsorized)
![Outlier Detection](assets/03_outlier_detection.png)

### Before vs. After Quality Scorecard
![Before vs After Summary](assets/04_before_vs_after_summary.png)

| Metric | Before Cleaning (Raw) | After Cleaning (Final) |
| :--- | :--- | :--- |
| **Total Rows** | `2,361` | `1,994` |
| **Total Null Cells** | `1,745` | **`0`** |
| **Exact Duplicate Rows** | `5` | **`0`** |
| **Company Whitespace Defects** | `11` | **`0`** |
| **Inconsistent Category / Country Labels** | `3` | **`0`** |
| **Core Schema Dtype Accuracy (9 cols)** | `2/9 (22.2%)` | **`9/9 (100.0%)`** |
