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
├── Inzamam_Level1_Task1/                  # Level 1 · Task 1: EDA on Retail Sales Data
│   ├── Inzamam_Level1_Task1.ipynb
│   ├── index.html                         # Interactive Retail Sales EDA Dashboard
│   ├── dashboard_data.js
│   ├── README.md
│   ├── requirements.txt
│   ├── data/customer_shopping_data.csv
│   └── assets/
├── Inzamam_Level1_Task3/                  # Level 1 · Task 3: Cleaning Data
│   ├── Inzamam_Level1_Task3.ipynb
│   ├── index.html                         # Interactive Before/After Data Quality Scorecard
│   ├── dashboard_data.js
│   ├── README.md
│   ├── requirements.txt
│   ├── data/
│   │   ├── layoffs_raw.csv
│   │   └── layoffs_cleaned.csv
│   └── assets/
└── Inzamam_Level2_Task1/                  # Level 2 · Task 1: Predicting House Prices
│   ├── Inzamam_Level2_Task1.ipynb
│   ├── index.html                         # Live House Price Predictor & Diagnostics UI
│   ├── model_data.js
│   ├── README.md
│   ├── requirements.txt
│   ├── data/ames_housing.csv
│   └── assets/
└── Inzamam_Level2_Task3/                  # Level 2 · Task 3: Credit Card Fraud Detection
    ├── Inzamam_Level2_Task3.ipynb
    ├── index.html                         # Interactive Fraud Threshold Simulator & ROC UI
    ├── fraud_data.js
    ├── README.md
    ├── requirements.txt
    ├── data/creditcard.csv.gz
    └── assets/
└── Inzamam_Level2_Task4/                  # Level 2 · Task 4: Android App Market Analysis
    ├── Inzamam_Level2_Task4.ipynb
    ├── index.html                         # Interactive Play Store & Plotly Opportunity UI
    ├── playstore_data.js
    ├── README.md
    ├── requirements.txt
    ├── data/
    │   ├── googleplaystore.csv
    │   └── googleplaystore_user_reviews.csv
    └── assets/
└── Inzamam_Level2_Task5/                  # Level 2 · Task 5: Autocomplete & Autocorrect NLP
    ├── Inzamam_Level2_Task5.ipynb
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
| **Level 1 · Task 1** | **EDA on Retail Sales Data** | Python, pandas, matplotlib, seaborn, Jupyter, Chart.js | [Inzamam_Level1_Task1.ipynb](Inzamam_Level1_Task1/Inzamam_Level1_Task1.ipynb) | [Live Dashboard](https://inzamam18.github.io/OIBSIP/Inzamam_Level1_Task1/) |
| **Level 1 · Task 3** | **Cleaning Data (Global Layoffs)** | Python, pandas, numpy, matplotlib, seaborn, Jupyter, Chart.js | [Inzamam_Level1_Task3.ipynb](Inzamam_Level1_Task3/Inzamam_Level1_Task3.ipynb) | [Live Dashboard](https://inzamam18.github.io/OIBSIP/Inzamam_Level1_Task3/) |
| **Level 2 · Task 1** | **Predicting House Prices (Linear Regression)** | Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter, Chart.js | [Inzamam_Level2_Task1.ipynb](Inzamam_Level2_Task1/Inzamam_Level2_Task1.ipynb) | [Live Predictor](https://inzamam18.github.io/OIBSIP/Inzamam_Level2_Task1/) |
| **Level 2 · Task 3** | **Credit Card Fraud Detection** | Python, pandas, scikit-learn, imbalanced-learn (SMOTE), matplotlib, seaborn, Chart.js | [Inzamam_Level2_Task3.ipynb](Inzamam_Level2_Task3/Inzamam_Level2_Task3.ipynb) | [Live Simulator](https://inzamam18.github.io/OIBSIP/Inzamam_Level2_Task3/) |
| **Level 2 · Task 4** | **Android App Market (Google Play Store)** | Python, pandas, numpy, matplotlib, seaborn, VADER, Plotly, Chart.js | [Inzamam_Level2_Task4.ipynb](Inzamam_Level2_Task4/Inzamam_Level2_Task4.ipynb) | [Live Dashboard](https://inzamam18.github.io/OIBSIP/Inzamam_Level2_Task4/) |
| **Level 2 · Task 5** | **Autocomplete & Autocorrect (NLP)** | Python, NLTK, pyspellchecker, textdistance, matplotlib, seaborn, Chart.js | [Inzamam_Level2_Task5.ipynb](Inzamam_Level2_Task5/Inzamam_Level2_Task5.ipynb) | [Live Playground](https://inzamam18.github.io/OIBSIP/Inzamam_Level2_Task5/) |

---

## How to Run Any Task Locally

```bash
git clone https://github.com/Inzamam18/OIBSIP.git
cd OIBSIP/Inzamam_Level1_Task3
pip install -r requirements.txt
jupyter notebook Inzamam_Level1_Task3.ipynb
```

To preview any interactive dashboard locally without a server, open `index.html`, `Inzamam_Level1_Task1/index.html`, or `Inzamam_Level1_Task3/index.html` directly in any browser.
