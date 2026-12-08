# Level 2 · Task 5: Autocomplete and Autocorrect Data Analytics (NLP)

> **Live Interactive NLP Playground:** https://inzamam18.github.io/OIBSIP/DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP/  
> **Jupyter Notebook:** [DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP.ipynb](DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP.ipynb) | **Interactive Render:** [nbviewer](https://nbviewer.org/github/Inzamam18/OIBSIP/blob/main/DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP/DataAnalytics-Level2_Task5-Autocomplete_Autocorrect_NLP.ipynb)

---

## 1. Objective
Analyse the efficiency and accuracy of **Autocomplete** (Bigram vs. Trigram + Backoff) and **Autocorrect** (`pyspellchecker`, Custom Levenshtein, and Jaro-Winkler) on a `~396,000`-token Project Gutenberg English text corpus (*The Adventures of Sherlock Holmes*, *Pride and Prejudice*, and *Dracula*), evaluating with **Precision, Recall, F1-Score, Top-3 Hit Rate, and Confusion Matrices**, and contrasting against production mobile keyboards like **Google Keyboard (Gboard)**.

---

## 2. Tools & Tech Stack
* **Python 3.13**
* **NLTK** — Sentence/word tokenisation, stopword removal, and `FreqDist`
* **collections (`Counter`, `defaultdict`)** — Fast Bigram and Trigram frequency tables
* **pyspellchecker & textdistance** — Edit-distance (`1–2` edits) and Jaro-Winkler spelling correction
* **pandas, matplotlib, seaborn** — Top-20 words bar chart and Before-vs-After confusion matrices
* **HTML / CSS / JavaScript + Chart.js** — Live interactive Autocomplete & Levenshtein Autocorrect playground

---

## 3. Results Summary

### Autocomplete (`3,000` Held-Out Trigram Contexts)
| Model | Precision@1 (Top-1 Acc) | Recall@3 (Top-3 Hit Rate) | Precision@3 |
| :--- | :---: | :---: | :---: |
| **Bigram Model** | `0.1110` | `0.2190` | `0.0730` |
| **Trigram + Backoff Model** | **`0.1290`** | **`0.2353`** | **`0.0784`** |

### Autocorrect (`30` Misspelled + `15` Valid = `45` Test Words)
| Algorithm | Misspelled Fixed | Overall Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Before Correction** | `0/30 (0.0%)` | `15/45 (33.3%)` | `—` | `0.000` | `—` |
| **`pyspellchecker`** | **`29/30 (96.7%)`** | **`44/45 (97.8%)`** | `1.0000` | **`0.9667`** | **`0.9831`** |
| **Custom Levenshtein (Corpus)** | **`29/30 (96.7%)`** | **`44/45 (97.8%)`** | `1.0000` | **`0.9667`** | **`0.9831`** |
| **Jaro-Winkler (`textdistance`)** | `27/30 (90.0%)` | `42/45 (93.3%)` | `1.0000` | `0.9000` | `0.9474` |

---

## 4. Visualisations
![Top 20 Frequent Content Words](assets/01_top20_frequent_words.png)
![Autocorrect Confusion Matrices](assets/02_autocorrect_confusion_matrices.png)
