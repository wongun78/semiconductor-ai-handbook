# Lab 1 · SECOM failure detection

[Lab 1 notebook](../labs/01_secom_baseline.ipynb) · [Open in Colab](https://colab.research.google.com/github/wongun78/semiconductor-ai-handbook/blob/main/labs/01_secom_baseline.ipynb)

At a fixed threshold of **0.50**, logistic regression catches **24 of 104 failures** and raises **202 false alarms**. Would catching those failures justify the extra inspections?

## Inputs and training

- [UCI SECOM](https://archive.ics.uci.edu/dataset/179/secom) contains 1,567 samples × 590 features, 104 failures (6.64%) and 41,951 missing values (NaNs). Keep timestamps out of the model.
- Use `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)` to keep the failure rate similar across folds. Each sample gets one out-of-fold (OOF) prediction while held out of training.
- Fit the entire pipeline on the four training folds only. Apply the fitted steps unchanged to the held-out fold. Repeat for all five folds.

```text
SimpleImputer(strategy="median")
→ VarianceThreshold()
→ StandardScaler()
→ LogisticRegression(C=0.1, class_weight="balanced", max_iter=3000)
```

Fill gaps with training medians, remove constant features, then standardize the remaining features. The classifier gives more weight to the rarer failure class.

## Read the pooled OOF results

True positives (TP) are detected failures, false negatives (FN) are missed failures, and false positives (FP) are false alarms.

| Model | TP | FN | FP | Precision | Recall | BER | AP |
|---|---:|---:|---:|---:|---:|---:|---:|
| Always Pass | 0 | 104 | 0 | — | 0.00% | 0.5000 | 0.0664 |
| Logistic Regression | 24 | 80 | 202 | 10.62% | 23.08% | 0.4537 | 0.1266 |

- **Precision** measures the share of alerts that identify failures. Always Pass raises no alerts, so its precision is undefined. **Recall** measures the share of failures caught.
- **Balanced error rate (BER)** averages the missed-failure rate and the false-alarm rate. Lower is better. **Average precision (AP)** summarizes how well scores rank failures across thresholds. Higher is better.
- **Inspection decision.** Both metrics improve over Always Pass. Weigh the cost of 24 avoided misses against 202 unnecessary inspections. The model still misses 80 failures.
- **Chapter 1 baseline.** Compare [Lab 2](../labs/02_secom_xgb_shap_stability.ipynb) with the logistic regression row using the same folds and fixed threshold.

## Three evaluation limits

Randomly shuffled folds leave three questions open.

1. Will performance hold on future production data?
2. Will it hold on previously unseen lots?
3. Will every feature be available when the alert must be issued?

Never commit `secom.zip` or extracted SECOM data, including `secom/`.
