# semiconductor-ai-handbook

## English Research Summary

**Research question.** At a fixed alert threshold, how many semiconductor manufacturing failures can each model detect, how many false alarms does it raise, and which features consistently contribute to XGBoost predictions?

**Method.** UCI SECOM contains 1,567 samples with 590 features, 104 failures (6.64%) and 41,951 missing values. We compared an always-pass baseline, logistic regression and XGBoost using five random stratified folds (seed 42). Each model learned only from its training fold. We pooled out-of-fold (OOF) predictions and classified scores of 0.50 or higher as failures.

### Verified results

| Model | TP | FN | FP | Precision | Recall | BER | AP |
|---|---:|---:|---:|---:|---:|---:|---:|
| Always Pass | 0 | 104 | 0 | — | 0.00% | 0.5000 | 0.0664 |
| Logistic Regression | 24 | 80 | 202 | 10.62% | 23.08% | 0.4537 | 0.1266 |
| XGBoost 3.5.0 | 20 | 84 | 54 | 27.03% | 19.23% | 0.4223 | 0.1816 |

TP counts detected failures, FN missed failures and FP false alarms. Always Pass raises no alerts, so its precision is undefined. Lower balanced error rate (BER) and higher average precision (AP) indicate better performance. AP uses continuous scores across thresholds.

Logistic regression detected more failures, while XGBoost raised fewer false alarms and achieved the highest AP.

**TreeSHAP stability.** Of the 27 distinct features in the union of the validation folds’ top 10 by mean absolute SHAP value, 3/27 appeared in all five lists. `Feature_060` ranked first in 5/5 folds.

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

Each notebook downloads SECOM independently. In a fresh Colab session, select **Runtime → Run all**. Compare the printed versions with the reference environment before comparing results.

**Reference versions:** NumPy 2.3.5, pandas 2.2.3, scikit-learn 1.8.0, XGBoost 3.5.0.

## Chương 1 · Mục lục lý thuyết

1. [Trung bình cộng và tỷ lệ đạt](theory/ch1_l1_mean_yield.md)
2. [Phương sai và độ lệch chuẩn](theory/ch1_l2_variance_std.md)
3. [Trung vị và giá trị ngoại lai](theory/ch1_l3_median_outlier.md)
4. [Chuẩn hóa Z-score và so sánh cảm biến khác đơn vị](theory/ch1_l4_zscore.md)
5. [Dữ liệu dạng bảng, ô trống và chống rò rỉ dữ liệu](theory/ch1_l5_tabular_nan_leakage.md)
6. [Mất cân bằng dữ liệu và thước đo đánh giá mô hình](theory/ch1_l6_imbalance_metrics.md)
7. [Hồi quy Logistic](theory/ch1_l7_logistic_regression.md)
8. [Cây quyết định, Random Forest và XGBoost](theory/ch1_l8_trees_rf_xgboost.md)
9. [Giải thích mô hình bằng Feature Importance và SHAP](theory/ch1_l9_feature_importance_shap.md)

## Cấu trúc kho

[theory/](theory/) chứa các bài lý thuyết và [labs/](labs/) chứa notebook thực hành. Xem [AGENTS.md](AGENTS.md) để tra cứu [quy tắc của kho](rules/) và các bước kiểm tra trước khi bàn giao.
