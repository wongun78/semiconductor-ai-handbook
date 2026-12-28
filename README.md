# semiconductor-ai-handbook

## Research summary

**Research question.** At a fixed alert threshold, how do logistic regression and XGBoost compare on failure detection and false alarms in semiconductor manufacturing? Which features consistently rank highest in XGBoost predictions?

**Method.** UCI SECOM contains 1,567 samples with 590 features, 104 failures (6.64%) and 41,951 missing values. We compared an always-pass baseline, logistic regression and XGBoost using five random stratified folds (seed 42). In each split, we fit the models and any preprocessing steps using only the training data. We pooled out-of-fold (OOF) predictions and classified scores of 0.50 or higher as failures.

### Verified results

| Model | TP | FN | FP | Precision | Recall | BER | AP |
|---|---:|---:|---:|---:|---:|---:|---:|
| Always Pass | 0 | 104 | 0 | — | 0.00% | 0.5000 | 0.0664 |
| Logistic Regression | 24 | 80 | 202 | 10.62% | 23.08% | 0.4537 | 0.1266 |
| XGBoost 3.5.0 | 20 | 84 | 54 | 27.03% | 19.23% | 0.4223 | 0.1816 |

TP counts detected failures, FN counts missed failures, and FP counts false alarms. Always Pass raises no alerts, so its precision is undefined. Lower balanced error rate (BER) and higher average precision (AP) indicate better performance. AP uses continuous scores across thresholds.

Logistic regression detected more failures, while XGBoost raised fewer false alarms and achieved the highest AP.

**TreeSHAP stability.** We ranked features by mean absolute SHAP value (MeanAbsSHAP) on each validation fold. Of the features that reached the top 10 at least once, 3/27 appeared in all five lists. `Feature_060` ranked first in 5/5 folds.

| Feature | MeanAbsSHAP |
|---|---:|
| `Feature_060` | 0.3305 |
| `Feature_034` | 0.2169 |
| `Feature_131` | 0.1728 |

[Verified Chapter 1 metrics](rules/repo-and-metrics.md)

### Limitations

1. Random stratified OOF measures performance within this dataset.
2. Generalization to future production periods or unseen lots remains untested.
3. TreeSHAP explains model predictions and cannot establish what caused a failure.

### Run the notebooks

| Notebook | Google Colab |
|---|---|
| [Logistic regression baseline](labs/01_secom_baseline.ipynb) | [Open in Colab](https://colab.research.google.com/github/wongun78/semiconductor-ai-handbook/blob/main/labs/01_secom_baseline.ipynb) |
| [XGBoost and TreeSHAP stability](labs/02_secom_xgb_shap_stability.ipynb) | [Open in Colab](https://colab.research.google.com/github/wongun78/semiconductor-ai-handbook/blob/main/labs/02_secom_xgb_shap_stability.ipynb) |

Both notebooks include Vietnamese explanations. Each downloads SECOM independently. In a fresh Colab session, select **Runtime → Run all**. Compare the printed versions with the reference environment before comparing results.

**Reference environment.** NumPy 2.3.5, pandas 2.2.3, scikit-learn 1.8.0, XGBoost 3.5.0.

## Chapter 1 · Theory lessons in Vietnamese

1. [Mean and yield](theory/ch1_l1_mean_yield.md)
2. [Variance and standard deviation](theory/ch1_l2_variance_std.md)
3. [Median and outliers](theory/ch1_l3_median_outlier.md)
4. [Z-scores for comparing sensors with different units](theory/ch1_l4_zscore.md)
5. [Tabular data, missing values, and data leakage](theory/ch1_l5_tabular_nan_leakage.md)
6. [Class imbalance and evaluation metrics](theory/ch1_l6_imbalance_metrics.md)
7. [Logistic regression](theory/ch1_l7_logistic_regression.md)
8. [Decision trees, random forests, and XGBoost](theory/ch1_l8_trees_rf_xgboost.md)
9. [Interpreting models with feature importance and SHAP](theory/ch1_l9_feature_importance_shap.md)

## Repository guide

Browse [theory lessons](theory/) and [lab notebooks](labs/). For editing guidelines and review checks, see [AGENTS.md](AGENTS.md) and the [project rules](rules/).
