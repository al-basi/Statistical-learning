# TMA4268 Statistical Learning

Course work for TMA4268 Statistisk læring (Spring 2026), NTNU.
Alper Yarenbasi, group 52.

---

## Oblig 2 - Heart Disease Classification

Binary classification of heart disease using the [Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) (Fedesoriano, 2021): 918 patients, 11 clinical features.

Two models compared:

| Model | Accuracy | AUC |
|---|---|---|
| Logistic Regression | 85.9% | 0.940 |
| Random Forest | 89.3% | 0.944 |

**Key findings:**
- Random forest outperforms logistic regression on both accuracy and AUC
- Most predictive features: `ST_Slope`, `Oldpeak`, `ExerciseAngina`, `MaxHR`
- Optimal `mtry = 2` selected via 5-fold cross-validation

**Selected plots:**

- Class distribution: [`class-balance-1.pdf`](Oblig2/Oblig2_files/figure-latex/class-balance-1.pdf)
- Predictor distributions by outcome: [`distributions-1.pdf`](Oblig2/Oblig2_files/figure-latex/distributions-1.pdf)
- Logistic regression coefficients: [`logistic-coef-1.pdf`](Oblig2/Oblig2_files/figure-latex/logistic-coef-1.pdf)
- Random forest variable importance: [`varimp-1.pdf`](Oblig2/Oblig2_files/figure-latex/varimp-1.pdf)
- ROC curves (both models): [`roc-curves-1.pdf`](Oblig2/Oblig2_files/figure-latex/roc-curves-1.pdf)
- CV AUC vs mtry: [`rf-cv-plot-1.pdf`](Oblig2/Oblig2_files/figure-latex/rf-cv-plot-1.pdf)

**Files:** `Oblig2/Oblig2.Rmd`, `Oblig2/heart.csv`

---

## Oblig 1

Theory and applied problems covering the bias-variance tradeoff, MSE decomposition, and related topics from the early modules.

**Files:** `Oblig1/Oblig1.Rmd`

---

## r_labs

R lab exercises following the course modules, based on the ISLR lab sections.

**Files:** `r_labs/CH_2.R`
