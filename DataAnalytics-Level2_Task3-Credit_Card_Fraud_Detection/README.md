# Level 2 · Task 3: Credit Card Fraud Detection

> **Live Interactive Threshold Simulator & Dashboard:** https://inzamam18.github.io/OIBSIP/DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection/  
> **Jupyter Notebook:** [DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection.ipynb](DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection.ipynb) | **Interactive Render:** [nbviewer](https://nbviewer.org/github/Inzamam18/OIBSIP/blob/main/DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection/DataAnalytics-Level2_Task3-Credit_Card_Fraud_Detection.ipynb)

---

## 1. Objective
Build an end-to-end machine learning pipeline to detect fraudulent financial transactions from the heavily imbalanced **Credit Card Fraud Detection** dataset (`284,807` transactions, `492` fraudulent = **`0.1727%`**), handle class imbalance without data leakage, evaluate models using **Precision, Recall, F1-Score, PR-AUC, and AUC-ROC**, interpret feature drivers, and design a scalable architecture for **1 million transactions/hour**.

---

## 2. Tools & Tech Stack
* **Python 3.13**
* **pandas & numpy** — Data ingestion (`data/creditcard.csv.gz`), time-of-day engineering (`Hour`), and summary statistics
* **scikit-learn** — Stratified `train_test_split`, `RobustScaler`, `LogisticRegression`, `RandomForestClassifier`, ROC/PR curves, confusion matrices
* **imbalanced-learn (`SMOTE`)** — Synthetic minority oversampling applied strictly on the training split (`sampling_strategy=0.20`)
* **matplotlib & seaborn** — Class imbalance plots, log-amount KDEs, hourly fraud spikes, ROC & PR curves, confusion matrices, and feature importance charts
* **HTML / CSS / JavaScript + Chart.js** — Interactive **Decision Threshold Simulator** (`0.10–0.90`) demonstrating live Recall vs. Precision trade-offs

---

## 3. Model Comparison & Results (`80/20` Stratified Split, `56,962` Test Rows, `98` Frauds)

| Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC | PR-AUC | Frauds Caught (TP) | Frauds Missed (FN) | False Alarms (FP) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline Logistic Regression** | `0.9992` | `0.8289` | `0.6429` | `0.7241` | `0.9591` | `0.7392` | `63` | `35` | `13` |
| **SMOTE + Logistic Regression** | `0.9937` | `0.1995` | **`0.8878`** | `0.3258` | `0.9711` | `0.7380` | **`87`** | **`11`** | `349` |
| **Balanced Random Forest** | `0.9994` | **`0.8229`** | `0.8061` | **`0.8144`** | `0.9638` | `0.8125` | `79` | `19` | `17` |
| **SMOTE + Random Forest** | `0.9992` | `0.7391` | `0.8673` | `0.7981` | **`0.9817`** | **`0.8691`** | `85` | `13` | `30` |

### Key Takeaways
* **Why Accuracy Fails:** Predicting `0` for every row gives `99.83%` accuracy and `0%` Recall; Baseline LR achieves `99.92%` accuracy while missing `35.7%` (`35/98`) of frauds.
* **Best Production Balance (`SMOTE + Random Forest`):** Delivers the highest **`AUC-ROC = 0.9817`** and **`PR-AUC = 0.8691`**, catching `85 / 98` frauds (`86.73%` Recall) with only `30` false alarms (`0.053%` false positive rate).
* **Late-Night Spike:** Fraud rate surges to **`1.713%` at 02:00 AM** (`10×` the `0.173%` average).
* **1M Tx/Hour Scalability:** Decouple offline `SMOTE` training from `<3 ms` ONNX/Treelite stateless inference, deploy a two-stage cascade (fast LR filter + RF scorer) behind Kafka/Flink/Redis velocity features, and monitor PSI drift.

---

## 4. Visualisations
![Class Imbalance](assets/01_class_imbalance.png)
![Amount and Time EDA](assets/02_amount_and_time_eda.png)
![ROC and PR Curves](assets/03_roc_and_pr_curves.png)
![Confusion Matrices](assets/04_confusion_matrices.png)
![Feature Importance](assets/05_feature_importance.png)
