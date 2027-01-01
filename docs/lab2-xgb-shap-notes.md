# Lab 2 · XGBoost and TreeSHAP stability

[Lab 2 notebook](../labs/02_secom_xgb_shap_stability.ipynb) · [Open in Colab](https://colab.research.google.com/github/wongun78/semiconductor-ai-handbook/blob/main/labs/02_secom_xgb_shap_stability.ipynb) · [Lab 1 baseline](lab1-walkthrough-notes.md)

At the fixed **0.50** threshold, XGBoost raises **148 fewer false alarms** than logistic regression but misses **4 more failures**. It still misses **84 of 104 failures**. Would the inspection time saved justify those extra misses?

## Compare out-of-fold (OOF) predictions

Use the same split as Lab 1 with `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`. Train on four folds and predict on the remaining fold. Pool the predictions so each sample contributes exactly once.

TP counts detected failures, FN counts missed failures, and FP counts false alarms.

| Model | TP | FN | FP | Precision | Recall | BER | AP |
|---|---:|---:|---:|---:|---:|---:|---:|
| Always Pass | 0 | 104 | 0 | — | 0.00% | 0.5000 | 0.0664 |
| Logistic Regression | 24 | 80 | 202 | 10.62% | 23.08% | 0.4537 | 0.1266 |
| XGBoost 3.5.0 | 20 | 84 | 54 | 27.03% | 19.23% | 0.4223 | 0.1816 |

- **Precision** is the share of alerts that identify failures. Always Pass issues no alerts, so its precision is undefined. **Recall** is the share of failures caught.
- XGBoost has the lowest **balanced error rate (BER)**, the average of the miss rate and false-alarm rate. Its higher **average precision (AP)** indicates better ranking across thresholds, even though recall falls at 0.50 compared with logistic regression.

## Check which features stay in the top 10

TreeSHAP estimates each feature’s contribution to a tree model’s score. Within each validation fold, rank features by their mean absolute contribution. **MeanAbsSHAP** averages those fold means across all five folds.

Of the 27 features that reached the top 10 at least once, only **3/27** appeared in all five folds. Only `Feature_060` ranked first every time.

| Feature | Rank in folds 1–5 | Top 10 appearances | MeanAbsSHAP |
|---|---|---:|---:|
| `Feature_060` | 1, 1, 1, 1, 1 | 5/5 | 0.3305 |
| `Feature_034` | 4, 2, 3, 2, 2 | 5/5 | 0.2169 |
| `Feature_131` | 3, 4, 2, 3, 5 | 5/5 | 0.1728 |

## Three limits

1. Evaluation covers only random, stratified OOF predictions on SECOM.
2. Performance on future production data and unseen lots remains untested.
3. Stable SHAP rankings show which features the model relies on. They cannot establish what caused a process failure.

Never commit `secom.zip` or extracted SECOM data, including `secom/`.
