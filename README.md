# Student Outcome Prediction

Predict student outcomes (Dropout / Enrolled / Graduate) using academic and financial data.

---

## Dataset

- `data.csv` – student academic records and financial info
- **Features engineered:**
  - `pass_rate_total` – overall pass rate across semesters
  - `grade_change` – change in grades from 1st to 2nd semester
  - `eval_rate_change` – change in evaluation completion rate
  - `total_without_eval` – number of units without evaluations
  - `financial_risk_flag` – flagged if debtor and tuition not up to date

---

## Models Tried

| Model                         | Accuracy | Macro-F1 | Dropout (P/R/F1) | Enrolled (P/R/F1) | Graduate (P/R/F1) |
|-----------------------------------|----------|----------|-----------------|-----------------|-----------------|
| Logistic Regression                | 0.73     | 0.64     | 0.75 / 0.69 / 0.72 | 0.49 / 0.29 / 0.36 | 0.76 / 0.91 / 0.83 |
| SVM (RBF kernel)                   | 0.75     | 0.67     | 0.83 / 0.69 / 0.76 | 0.49 / 0.34 / 0.40 | 0.78 / 0.94 / 0.85 |
| Base Random Forest                  | 0.77     | 0.69     | 0.82 / 0.73 / 0.77 | 0.53 / 0.36 / 0.43 | 0.79 / 0.93 / 0.86 |
| SMOTE                               | 0.77     | 0.72     | 0.86 / 0.72 / 0.79 | 0.52 / 0.53 / 0.53 | 0.82 / 0.89 / 0.85 |
| SMOTE + Feature Engineering         | 0.77     | 0.72     | 0.85 / 0.72 / 0.78 | 0.52 / 0.57 / 0.54 | 0.83 / 0.88 / 0.85 |
| Balanced RF + Feature Engineering   | 0.74     | 0.71     | 0.87 / 0.68 / 0.76 | 0.44 / 0.66 / 0.53 | 0.85 / 0.82 / 0.83 |
| Balanced RF + SMOTE + Feature Eng.  | 0.77     | 0.72     | 0.85 / 0.70 / 0.77 | 0.51 / 0.58 / 0.54 | 0.83 / 0.88 / 0.85 |
| Balanced RF + SMOTE + Feature Eng. + Hyperparam Tuning | 0.78 | 0.73 | 0.87 / 0.72 / 0.79 | 0.52 / 0.58 / 0.55 | 0.82 / 0.88 / 0.85 |


> **Final chosen model:** BalancedRandomForestClassifier with 200 trees, no replacement, random_state=1 (see `models_rf_final.ipynb`).

---

## Visuals

**Normalized Confusion Matrix**

![Confusion Matrix](results/conf_matrix.png)

**Top-10 Feature Importances**

![Top Features](results/top_features.png)