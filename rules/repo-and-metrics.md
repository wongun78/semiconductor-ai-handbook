# Repository and metrics

This file is the single source of truth for Chapter 1 SECOM results. Never recompute or change these values. When updating the [README](../README.md), copy the values exactly and compare each row against the tables below.

Never commit `secom.zip` or an extracted `secom/` directory anywhere in the repository.

## Chapter 1 · Verified SECOM results

SECOM contains 1,567 samples with 590 features, 104 failures (6.64%), and 41,951 missing values. Evaluation used 5-fold stratified out-of-fold predictions and a classification threshold of 0.50.

| Model | TP | FN | FP | Precision | Recall | BER | AP |
|---|---:|---:|---:|---:|---:|---:|---:|
| Always Pass | 0 | 104 | 0 | — | 0.00% | 0.5000 | 0.0664 |
| Logistic Regression | 24 | 80 | 202 | 10.62% | 23.08% | 0.4537 | 0.1266 |
| XGBoost 3.5.0 | 20 | 84 | 54 | 27.03% | 19.23% | 0.4223 | 0.1816 |

TP counts detected failures, FN counts missed failures, and FP counts false alarms. Always Pass raises no alerts, so its precision is undefined. BER stands for balanced error rate and AP for average precision.

### TreeSHAP stability

Of the features that ranked in the top 10 in at least one validation fold, 3/27 appeared in the top 10 in 5/5 folds. `Feature_060` ranked first in 5/5 folds.

| Feature | MeanAbsSHAP |
|---|---:|
| `Feature_060` | 0.3305 |
| `Feature_034` | 0.2169 |
| `Feature_131` | 0.1728 |
