---
name: scikit-learn-model-evaluation
description: Use when reviewing or improving scikit-learn model training, preprocessing, cross-validation, metrics, leakage prevention, reproducibility, and pipeline evaluation.
---

# scikit-learn Model Evaluation

Use this workflow for scikit-learn model work:

1. Identify the task type, dataset split strategy, target leakage risks, preprocessing steps, and evaluation metric.
2. Keep transformations inside pipelines when they learn from data, especially scaling, encoding, imputation, and feature selection.
3. Match validation strategy to the data: stratified, grouped, time-series, nested, or holdout as appropriate.
4. Compare baselines before tuning complex models, and separate model selection from final evaluation.
5. Track randomness, class imbalance, calibration, confidence intervals, and failure modes by segment.
6. Verify with reproducible scripts, saved parameters, and metrics that can be regenerated from source data.
7. Report metric limitations, leakage assumptions, and deployment data drift risks.

Do not optimize a leaderboard metric while ignoring leakage, split validity, or baseline performance.
