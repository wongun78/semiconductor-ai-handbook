# Case A outreach summary and limits

**Smart Manufacturing / Industrial AI · Graduate research assistant (RA) outreach to labs in Korea · Target start T1–T2/2027**

## SECOM failure detection

SECOM has 1,567 samples × 590 features, including 104 failures (6.64%) and 41,951 missing values (NaNs). Evaluation used randomized 5-fold stratified cross-validation (seed 42). The alert counts, precision, recall, and balanced error rate (BER) come from out-of-fold (OOF) predictions at a threshold of 0.50. Average precision (AP) summarizes the ranking across thresholds.

| Model | Detected failures (TP) | Missed failures (FN) | False alarms (FP) | Precision | Recall | BER | AP |
|---|---:|---:|---:|---:|---:|---:|---:|
| Always Pass | 0 | 104 | 0 | — | 0.00% | 0.5000 | 0.0664 |
| Logistic Regression (balanced class weights) | 24 | 80 | 202 | 10.62% | 23.08% | 0.4537 | 0.1266 |
| XGBoost 3.5.0 | 20 | 84 | 54 | 27.03% | 19.23% | 0.4223 | 0.1816 |

Always Pass raises zero alerts, so its precision is undefined. In the TreeSHAP analysis of feature contributions to model predictions, 3 of the 27 features that appeared in the top 10 at least once ranked in the top 10 across all five validation folds. [Verified SECOM results](../rules/repo-and-metrics.md)

## Limitations

- The reported results come from random stratified OOF evaluation only.
- Generalization to later production periods or unseen lots has yet to be evaluated.
- SHAP values describe contributions to model predictions and cannot establish what causes process failures.

## Email pitch

I am seeking a graduate RA position in your lab for T1–T2/2027, with an interest in semiconductor failure detection and inspection decisions. In my SECOM study, XGBoost reached an average precision of 0.1816 and raised 54 false alarms versus 202 for balanced logistic regression, while detecting 20 failures versus 24 at the same threshold. I used TreeSHAP to check which features consistently contributed to predictions across validation folds. I would welcome the opportunity to discuss how I could contribute to your lab’s industrial AI research, particularly by validating failure detection models on future production periods and unseen lots.
