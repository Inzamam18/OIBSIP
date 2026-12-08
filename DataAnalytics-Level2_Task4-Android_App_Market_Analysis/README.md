# Level 2 · Task 4: Unveiling the Android App Market (Google Play Store Analysis)

> **Live Interactive Dashboard (with Plotly Opportunity Map):** https://inzamam18.github.io/OIBSIP/DataAnalytics-Level2_Task4-Android_App_Market_Analysis/  
> **Jupyter Notebook:** [DataAnalytics-Level2_Task4-Android_App_Market_Analysis.ipynb](DataAnalytics-Level2_Task4-Android_App_Market_Analysis.ipynb) | **Interactive Render:** [nbviewer](https://nbviewer.org/github/Inzamam18/OIBSIP/blob/main/DataAnalytics-Level2_Task4-Android_App_Market_Analysis/DataAnalytics-Level2_Task4-Android_App_Market_Analysis.ipynb)

---

## 1. Objective
Perform a comprehensive end-to-end analysis of the **Google Play Store ecosystem** — loading and cleaning messy real-world app (`10,841` rows) and user review (`64,295` rows) datasets, exploring category saturation, ratings, app size vs. installs, pricing and revenue estimates, conducting **VADER sentiment analysis**, building an interactive **`plotly`** visualisation, and presenting **3 data-driven launch insights** for app developers.

---

## 2. Tools & Tech Stack
* **Python 3.13**
* **pandas & numpy** — Separate ingestion, deduplication, type conversion (`Installs`, `Size`, `Price`, `Reviews`, `Last Updated`), and revenue estimation
* **vaderSentiment (`VADER`)** — Polarity scoring and Positive/Neutral/Negative classification across `29,692` unique user reviews
* **matplotlib, seaborn & plotly** — Category saturation, ratings, size-vs-installs, pricing/revenue, VADER sentiment charts, and interactive Plotly Opportunity Map
* **HTML / CSS / JavaScript + Plotly.js + Chart.js** — Live interactive web dashboard

---

## 3. Key Findings
1. **Data Cleaning:** Removed `1` shifted/corrupted row (`Life Made WI-Fi Touchscreen Photo Frame`) and `1,181` duplicate app snapshots (`10,841 → 9,659` unique apps); parsed `"10,000+"` installs, `"19M"/"14k"` sizes (`Size_MB`), `"$4.99"` prices (`Price_USD`), and `29,692` non-null unique user reviews.
2. **Category Saturation:** **`FAMILY` (`1,877` apps, `19.4%`), `GAME` (`945`, `9.8%`), and `TOOLS` (`829`, `8.6%`)** make up **`37.8%`** of the store.
3. **Ratings:** Mean rating is **`4.173`** (`median = 4.30` across `8,196` rated apps); niche verticals **`EVENTS` (`4.44`), `ART_AND_DESIGN` (`4.36`), and `EDUCATION` (`4.35`)** rank highest, while `DATING` (`3.97`) and `TOOLS` (`4.04`) trail.
4. **Size vs. Installs:** Weak linear correlation (**`r = 0.1342`**) and moderate log–log correlation (**`r = 0.2995`**).
5. **Pricing & Revenue:** **`92.2%` Free (`8,905`) vs. `7.8%` Paid (`754`)**; `75%` of paid apps are `<= $4.99` (`median = $2.99`). Top gross revenue estimates (`Price × Installs`): **`FAMILY` (`$115.7M`), `LIFESTYLE` (`$57.6M`), `GAME` (`$40.7M`), `FINANCE` (`$25.7M`)**.
6. **VADER Sentiment:** **`68.0%` Positive (`20,196`), `19.8%` Negative (`5,866`), `12.2%` Neutral (`3,630`)**. `AUTO_AND_VEHICLES` (`82.3%` Pos) and `EVENTS` (`80.1%` Pos) lead satisfaction, whereas `VIDEO_PLAYERS` (`31.9%` Neg) and `SOCIAL` (`31.5%` Neg) show highest user frustration.

---

## 4. Visualisations
![Category Saturation](assets/01_category_saturation.png)
![Ratings Analysis](assets/02_ratings_analysis.png)
![Size vs Installs](assets/03_size_vs_installs.png)
![Pricing and Revenue](assets/04_pricing_and_revenue.png)
![VADER Sentiment Analysis](assets/05_vader_sentiment_analysis.png)
