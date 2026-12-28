# Lab conventions

## All notebooks

- Make each notebook runnable from start to finish in a fresh Google Colab session. Identify the data source and explain how to load it.
- Record library versions, random seeds where applicable, the split strategy, and evaluation metrics. Choose splits that reflect when predictions are made and which samples or groups the model must generalize to.
- For each split or fold, fit preprocessing steps, feature selectors, and models only on the training partition. Apply the fitted pipeline to held-out data without refitting.
- Review saved outputs before sharing. Keep only necessary results and exclude personal paths, credentials, and raw data.

## Chapter 1 · SECOM

- Download SECOM from UCI automatically if absent and read the files directly from the ZIP archive.
- Treat failure as the positive class. Use `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`.
- Collect one out-of-fold (OOF) prediction per sample in the original row order. Classify scores at or above 0.50 as failures. Use continuous scores for average precision (AP).
- Cite the [verified Chapter 1 results](repo-and-metrics.md).
