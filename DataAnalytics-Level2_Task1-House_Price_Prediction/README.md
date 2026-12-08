# Level 2 · Task 1: Predicting House Prices with Linear Regression

> **Live Interactive House Price Simulator:** https://inzamam18.github.io/OIBSIP/DataAnalytics-Level2_Task1-House_Price_Prediction/  
> **Jupyter Notebook:** [DataAnalytics-Level2_Task1-House_Price_Prediction.ipynb](DataAnalytics-Level2_Task1-House_Price_Prediction.ipynb) | **Interactive Render:** [nbviewer](https://nbviewer.org/github/Inzamam18/OIBSIP/blob/main/DataAnalytics-Level2_Task1-House_Price_Prediction/DataAnalytics-Level2_Task1-House_Price_Prediction.ipynb)

---

## 1. Objective
Build, interpret, and evaluate a **Linear Regression** model predicting residential house prices (`SalePrice`) on the **Ames Housing Dataset** (`2,930` properties, `83` columns) using features covering living area, location (`Neighborhood`, `MS Zoning`), room counts, engineered property age (`House_Age`, `Remod_Age`), and construction quality — and compare baseline OLS Linear Regression against regularised **Ridge** and **Lasso** models.

---

## 2. Tools & Tech Stack
* **Python 3.13**
* **pandas & numpy** — Data loading, feature engineering, imputation, and array computation
* **scikit-learn** — `train_test_split`, `StandardScaler`, `OneHotEncoder`, `ColumnTransformer`, `Pipeline`, `LinearRegression`, `RidgeCV`, `LassoCV`, and regression evaluation metrics (`MSE`, `RMSE`, `MAE`, `R²`)
* **matplotlib & seaborn** — Target distributions, correlation heatmap, actual vs. predicted scatter plots, residual diagnostics, and coefficient impact charts
* **HTML / CSS / JavaScript + Chart.js** — Live interactive House Price Estimator powered by the exact trained `scikit-learn` weights

---

## 3. Steps Performed
1. **EDA & Target Inspection:** Inspected `2,930 × 83` dataset, audited `15,749` missing cells across `27` columns, and analyzed `SalePrice` (`$12,789`–`$755,000`, mean `$180,796`, median `$160,000`).
2. **Feature Selection & Engineering:** Selected `21` domain-relevant predictors across area, location, rooms, age, and quality (`House_Age` and `Remod_Age` engineered from `Yr Sold - Year Built` / `Year Remod/Add`), excluding ID columns and >80%-empty attributes.
3. **Imputation & One-Hot Encoding:** Filled `Bsmt Qual` nulls (`80`) with `'None'` (no basement) and numeric nulls (`Lot Frontage`, etc.) with medians (`0` nulls remaining); expanded `8` categorical features with `OneHotEncoder(drop='first')` (`21 → 70` total / `69` training features).
4. **Correlation Heatmap:** Identified `Overall Qual` (`r = 0.799`), `Gr Liv Area` (`r = 0.707`), `Garage Cars` (`r = 0.648`), and `Total Bsmt SF` (`r = 0.632`) as top positive drivers, and `House_Age` (`r = -0.559`) as top negative numeric driver.
5. **Model Training & Evaluation (`80/20` Split):** Trained `LinearRegression` inside a leak-free `Pipeline` (`2,344` train / `586` test rows).
6. **Diagnostic Plots & Coefficient Analysis:** Verified linear fit via Actual vs. Predicted scatter and Residual plots, and ranked Top 10 Positive & Negative price impact coefficients.
7. **Bonus Regularisation Comparison:** Benchmarked OLS Linear Regression against cross-validated **Ridge (`RidgeCV`)** and **Lasso (`LassoCV`)**.

---

## 4. Model Results & Visualisations

| Model | Test MSE | Test RMSE ($) | Test MAE ($) | Test R² Score | Active Features |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Linear Regression (OLS)** | `954,345,074` | `$30,892.48` | `$17,799.89` | `0.8810` | `69` |
| **Ridge (`alpha = 0.46`)** | `952,839,631` | **`$30,868.10`** | `$17,770.15` | **`0.8812`** | `69` |
| **Lasso (`alpha = 8.38`)** | `953,599,485` | `$30,880.41` | **`$17,751.36`** | `0.8811` | `65` |

### Target Distribution & Correlation Heatmap
![SalePrice Distribution](assets/01_target_distribution.png)
![Correlation Heatmap](assets/02_correlation_heatmap.png)

### Actual vs. Predicted & Residual Diagnostics
![Actual vs Predicted and Residual Plots](assets/03_diagnostics_actual_residual.png)

### Feature Coefficients & Regularised Model Comparison
![Top Positive and Negative Coefficients](assets/04_feature_coefficients.png)
![Model Comparison](assets/05_model_comparison.png)
