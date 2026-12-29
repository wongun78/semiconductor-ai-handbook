# Faculty outreach checklist

Before sharing the [handbook](../README.md), connect the faculty lab’s work to one question from Chapter 1. How should a semiconductor fab weigh missed failures against false alarms when deciding which samples to inspect?

## Chapter 1 highlights

- [ ] Check the figures against the [verified SECOM results](../rules/repo-and-metrics.md). The table reports pooled out-of-fold (OOF) balanced error rate (BER) and average precision (AP).

| Model | OOF BER ↓ | OOF AP ↑ |
|---|---:|---:|
| Logistic Regression | 0.4537 | 0.1266 |
| XGBoost 3.5.0 | 0.4223 | 0.1816 |

- [ ] Explain the trade-off. At the 0.50 threshold, logistic regression detected more failures, while XGBoost raised fewer false alarms. AP uses continuous scores across thresholds.
- [ ] Define TreeSHAP stability. Of the features that ranked in the top 10 by mean absolute SHAP value in at least one validation fold, 3/27 made the top 10 in all five folds.

## Three limitations to state

- [ ] Random stratified five-fold OOF evaluation (seed 42) measures performance within SECOM.
- [ ] Generalization to future production periods or unseen lots remains untested.
- [ ] TreeSHAP explains model predictions. A stable feature ranking cannot establish the cause of a failure.

## Colab run notes

- [ ] Check both links from a signed-out browser. The notebooks contain Vietnamese explanations.
  - [Open logistic regression in Colab](https://colab.research.google.com/github/wongun78/semiconductor-ai-handbook/blob/main/labs/01_secom_baseline.ipynb)
  - [Open XGBoost and TreeSHAP in Colab](https://colab.research.google.com/github/wongun78/semiconductor-ai-handbook/blob/main/labs/02_secom_xgb_shap_stability.ipynb)
- [ ] Start each notebook in a fresh session and select **Runtime → Run all**. Each notebook downloads SECOM from UCI if the archive is missing.
- [ ] Compare the printed versions with the reference environment (NumPy 2.3.5, pandas 2.2.3, scikit-learn 1.8.0, XGBoost 3.5.0). Record any differences separately and preserve the verified outputs.

## Repository hygiene

- [ ] Review `git ls-files` and `git status --short`. Confirm that no raw SECOM data is tracked, staged, or attached to the email. Check for `secom.zip`, extracted `secom/` directories, `secom.data`, and `secom_labels.data`.
- [ ] Inspect saved notebook outputs for raw observations, personal paths, and credentials before sharing the repository link.
