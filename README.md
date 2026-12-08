# OIBSIP — Data Analytics Internship Repository

**Intern:** Inzamamul Haque Hamid Ali Khan
**Domain:** Data Analytics  
**Live Portfolio & Interactive Demos:** https://inzamam18.github.io/OIBSIP/  
**GitHub Repository:** https://github.com/Inzamam18/OIBSIP

---

## Repository Structure

All internship tasks are maintained inside this single `OIBSIP` repository using the `Inzamam_Task<N>` naming format, each containing a self-contained Jupyter Notebook, dataset, static visualisations, interactive live web dashboard, and dedicated documentation.

```text
OIBSIP/
├── index.html                         # Live Portfolio Hub (GitHub Pages)
├── README.md                          # Master repository overview
├── .gitignore
└── Inzamam_Task1/                     # Task 1: EDA on Retail Sales Data
    ├── Inzamam_Task1.ipynb            # Fully executed Jupyter Notebook
    ├── index.html                     # Interactive Retail Sales EDA Dashboard
    ├── dashboard_data.js              # Pre-aggregated real metrics (99,457 rows)
    ├── README.md                      # Detailed Task 1 documentation & charts
    ├── requirements.txt
    ├── data/
    │   └── customer_shopping_data.csv
    └── assets/                        # High-resolution matplotlib/seaborn charts
```

---

## Completed Tasks

| Task | Title | Tools & Stack | Notebook | Live Interactive Demo |
| :--- | :--- | :--- | :--- | :--- |
| **Task 1** | **EDA on Retail Sales Data** | Python, pandas, matplotlib, seaborn, Jupyter, Chart.js | [Inzamam_Task1.ipynb](Inzamam_Task1/Inzamam_Task1.ipynb) | [Live Dashboard](https://inzamam18.github.io/OIBSIP/Inzamam_Task1/) |

---

## How to Run Any Task Locally

```bash
git clone https://github.com/Inzamam18/OIBSIP.git
cd OIBSIP/Inzamam_Task1
pip install -r requirements.txt
jupyter notebook Inzamam_Task1.ipynb
```

To preview the interactive dashboard locally, open `index.html` or `Inzamam_Task1/index.html` directly in any browser.
