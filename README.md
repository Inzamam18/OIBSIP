# OIBSIP — Data Analytics Internship Repository

**Intern:** Inzamamul Haque Hamid Ali Khan  
**Domain:** Data Analytics  
**Live Portfolio & Interactive Demos:** https://inzamam18.github.io/OIBSIP/  
**GitHub Repository:** https://github.com/Inzamam18/OIBSIP

---

## Repository Structure

All internship tasks are maintained inside this single `OIBSIP` repository using the `Inzamam_Level<L>_Task<N>` naming format, each containing a fully executed Jupyter Notebook, raw/cleaned datasets, static visualisations, an interactive live web dashboard, and dedicated documentation.

```text
OIBSIP/
├── index.html                             # Live Portfolio Hub (GitHub Pages)
├── README.md                              # Master repository overview
├── .gitignore
├── DataAnalytics-Level1_Task1-Retail_Sales_EDA/                  # Level 1 · Task 1: EDA on Retail Sales Data
│   ├── DataAnalytics-Level1_Task1-Retail_Sales_EDA.ipynb
│   ├── index.html                         # Interactive Retail Sales EDA Dashboard
│   ├── dashboard_data.js
│   ├── README.md
│   ├── requirements.txt
│   ├── data/customer_shopping_data.csv
│   └── assets/
├── DataAnalytics-Level1_Task3-Data_Cleaning/                  # Level 1 · Task 3: Cleaning Data
│   ├── DataAnalytics-Level1_Task3-Data_Cleaning.ipynb
│   ├── index.html                         # Interactive Before/After Data Quality Scorecard
│   ├── dashboard_data.js
│   ├── README.md
│   ├── requirements.txt
│   ├── data/
│   │   ├── layoffs_raw.csv
│   │   └── layoffs_cleaned.csv
│   └── assets/
└── DataAnalytics-Level2_Task1-House_Price_Prediction/                  # Level 2 · Task 1: Predicting House Prices
│   ├── DataAnalytics-Level2_Task1-House_Price_Prediction.ipynb
│   ├── index.html                         # Live House Price Predictor & Diagnostics UI
│   ├── model_data.js
│   ├── README.md
│   ├── requirements.txt
│   ├── data/ames_housing.csv
│   └── assets/
└── DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection/                  # Level 2 · Task 3: Credit Card Fraud Detection
    ├── DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection.ipynb
    ├── index.html                         # Interactive Fraud Threshold Simulator & ROC UI
    ├── fraud_data.js
    ├── README.md
    ├── requirements.txt
    ├── data/creditcard.csv.gz
    └── assets/
└── DataAnalytics-Level2_Task4-Android_App_Market_Analysis/                  # Level 2 · Task 4: Android App Market Analysis
    ├── DataAnalytics-Level2_Task4-Android_App_Market_Analysis.ipynb
    ├── index.html                         # Interactive Play Store & Plotly Opportunity UI
    ├── playstore_data.js
    ├── README.md
    ├── requirements.txt
    ├── data/
    │   ├── googleplaystore.csv
    │   └── googleplaystore_user_reviews.csv
    └── assets/
└── DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP/                  # Level 2 · Task 5: Autocomplete & Autocorrect NLP
    ├── DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP.ipynb
    ├── index.html                         # Live Autocomplete & Autocorrect Playground
    ├── nlp_data.js
    ├── README.md
    ├── requirements.txt
    ├── data/gutenberg_corpus.txt
    └── assets/
```

---

## Completed Tasks

| Level & Task | Title | Tools & Stack | Notebook | Live Interactive Demo |
| :--- | :--- | :--- | :--- | :--- |
| **Level 1 · Task 1** | **EDA on Retail Sales Data** | Python, pandas, matplotlib, seaborn, Jupyter, Chart.js | [DataAnalytics-Level1_Task1-Retail_Sales_EDA.ipynb](DataAnalytics-Level1_Task1-Retail_Sales_EDA/DataAnalytics-Level1_Task1-Retail_Sales_EDA.ipynb) | [Live Dashboard](https://inzamam18.github.io/OIBSIP/DataAnalytics-Level1_Task1-Retail_Sales_EDA/) |
| **Level 1 · Task 3** | **Cleaning Data (Global Layoffs)** | Python, pandas, numpy, matplotlib, seaborn, Jupyter, Chart.js | [DataAnalytics-Level1_Task3-Data_Cleaning.ipynb](DataAnalytics-Level1_Task3-Data_Cleaning/DataAnalytics-Level1_Task3-Data_Cleaning.ipynb) | [Live Dashboard](https://inzamam18.github.io/OIBSIP/DataAnalytics-Level1_Task3-Data_Cleaning/) |
| **Level 2 · Task 1** | **Predicting House Prices (Linear Regression)** | Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter, Chart.js | [DataAnalytics-Level2_Task1-House_Price_Prediction.ipynb](DataAnalytics-Level2_Task1-House_Price_Prediction/DataAnalytics-Level2_Task1-House_Price_Prediction.ipynb) | [Live Predictor](https://inzamam18.github.io/OIBSIP/DataAnalytics-Level2_Task1-House_Price_Prediction/) |
| **Level 2 · Task 3** | **Credit Card Fraud Detection** | Python, pandas, scikit-learn, imbalanced-learn (SMOTE), matplotlib, seaborn, Chart.js | [DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection.ipynb](DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection/DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection.ipynb) | [Live Simulator](https://inzamam18.github.io/OIBSIP/DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection/) |
| **Level 2 · Task 4** | **Android App Market (Google Play Store)** | Python, pandas, numpy, matplotlib, seaborn, VADER, Plotly, Chart.js | [DataAnalytics-Level2_Task4-Android_App_Market_Analysis.ipynb](DataAnalytics-Level2_Task4-Android_App_Market_Analysis/DataAnalytics-Level2_Task4-Android_App_Market_Analysis.ipynb) | [Live Dashboard](https://inzamam18.github.io/OIBSIP/DataAnalytics-Level2_Task4-Android_App_Market_Analysis/) |
| **Level 2 · Task 5** | **Autocomplete & Autocorrect (NLP)** | Python, NLTK, pyspellchecker, textdistance, matplotlib, seaborn, Chart.js | [DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP.ipynb](DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP/DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP.ipynb) | [Live Playground](https://inzamam18.github.io/OIBSIP/DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP/) |

---

## How to Run Any Task Locally

```bash
git clone https://github.com/Inzamam18/OIBSIP.git
cd OIBSIP/DataAnalytics-Level1_Task3-Data_Cleaning
pip install -r requirements.txt
jupyter notebook DataAnalytics-Level1_Task3-Data_Cleaning.ipynb
```

To preview any interactive dashboard locally without a server, open `index.html`, `DataAnalytics-Level1_Task1-Retail_Sales_EDA/index.html`, or `DataAnalytics-Level1_Task3-Data_Cleaning/index.html` directly in any browser.
