![Fraud Detection Cover](assets/cover.png)

# Why Your Fraud Detection System Catches Almost Nothing
### Feature-Driven Fraud Detection on 6.3 Million Transactions

[![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square&logo=python)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-orange?style=flat-square)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-2.0-red?style=flat-square)](https://xgboost.readthedocs.io/)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/Dataset-CC%20BY--SA%204.0-lightgrey?style=flat-square)](https://creativecommons.org/licenses/by-sa/4.0/)

---

## Overview

The existing rule-based detection flag in this dataset catches **16 out of 8,213 confirmed fraud cases** — a catch rate of 0.19%. This project replaces that rule with a feature-engineered, data-driven approach that achieves:

| Metric | Score |
|---|---|
| AUPRC (primary) | 0.9981 |
| AUROC | 0.9990 |
| F1 Score | 0.9985 |
| Fraud recall | 99.70% |
| False alarm rate | 0.00% |

Three engineered features account for over **70% of the model's discriminating power** — none of them existed in the raw data.

---

## Dataset

**PaySim** — Synthetic Financial Datasets for Fraud Detection
- 6,362,620 transactions across 5 types
- 8,213 confirmed fraud cases (0.129% of full dataset)
- Imbalance ratio: 1:336 (fraud-relevant subset)
- Source: [Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1) · License: CC BY-SA 4.0

> The dataset CSV is not included in this repo due to file size (1.5GB). Download it directly from Kaggle and place it in a `dataset/` folder before running the notebook.

---

## Key Findings

**Fraud is structurally confined** — all fraudulent activity occurs exclusively in `TRANSFER` and `CASH_OUT` transactions. Processing all 5 types adds noise without adding signal.

**Zero balances are evidence, not missing data** — 49.56% of fraudulent destination accounts show zero balances before and after a non-zero transfer, compared to just 0.06% of genuine transactions. Imputing these zeros would erase the most important signal in the dataset.

**Proportional drain beats absolute amount** — `drainRatioOrig` (amount / origin balance) outperforms raw transaction amount as a fraud indicator because the same transfer looks completely different depending on the account it comes from.

**The model learned target selection** — `oldBalanceOrig`, a completely raw feature, ranked 3rd in importance at 10.53%. The model independently discovered that fraudsters target accounts with meaningful balances.

---

## Feature Engineering

| Feature | Importance | Description |
|---|---|---|
| `anomalyBalanceOrig` | 0.3192 | Accounting discrepancy at origin account |
| `drainRatioOrig` | 0.3174 | Proportional drain: amount / (oldBalanceOrig + 1) |
| `oldBalanceOrig` | 0.1053 | Raw origin balance (model learned target selection) |
| `fullDrainFlag` | 0.0905 | Binary: account emptied from positive to zero |

---

## Project Structure

```
fraud-detection/
│
├── fraud_detection.ipynb     # Full analysis notebook
├── README.md
├── assets/
│   └── cover.png             # Cover image
└── dataset/                  # Place CSV here (not committed)
    └── PS_20174392719_1491204439457_log.csv
```

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/samdamz18/fraud_detection.git
cd fraud_detection

# 2. Install dependencies
pip install pandas numpy scikit-learn xgboost matplotlib seaborn plotly jupyter

# 3. Download dataset from Kaggle and place in dataset/ folder

# 4. Launch notebook
jupyter notebook fraud_detection.ipynb
```

---

## Tech Stack

`Python` · `scikit-learn` · `XGBoost` · `pandas` · `NumPy` · `matplotlib` · `seaborn` · `Plotly`

---

## Article

Read the full write-up: [**Medium**](https://medium.com/@sammzy/why-your-fraud-detection-system-probably-catches-almost-nothing-8a9da0a8d928) <!-- replace with your published link -->

---

## Related Work

This project is part of a series on imbalanced financial data. See also:
[Classifying 128 Million Financial Transactions](https://medium.com/@sammzy/classifying-128-million-financial-transactions-63ba864c0c9e) — streaming ML pipeline with a 79,988:1 class imbalance.

---

## Author

**Samuel Ojo** · Data Analyst · Nigeria
[LinkedIn](https://www.linkedin.com/in/samuel-adedamola-ojo/) · [Medium](https://medium.com/@sammzy)
