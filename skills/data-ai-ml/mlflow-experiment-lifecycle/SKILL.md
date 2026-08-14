---
name: mlflow-experiment-lifecycle
description: Use when designing, reviewing, debugging, or operating MLflow experiments, tracking, model packaging, model registry, evaluation, deployment promotion, and artifact management.
---

# MLflow Experiment Lifecycle

Use this workflow for MLflow work:

1. Identify the MLflow version, tracking server, backend store, artifact store, authentication boundary, experiment scope, model registry, and deployment target.
2. Trace a run from reproducible inputs and code revision through parameters, metrics, artifacts, signatures, evaluation results, registered model versions, and promotion decisions.
3. Require stable dataset references, explicit environment dependencies, model signatures, input examples when appropriate, and comparison metrics with known evaluation conditions.
4. Keep experiment names, tags, artifact retention, access controls, and promotion stages consistent with team ownership and release policy.
5. Validate tracking, artifact retrieval, model loading, and the smallest realistic inference or evaluation path before promoting a model version.
6. Report non-reproducible inputs, metric leakage, missing lineage, incompatible model environments, untested serving behavior, and retention risks separately.

Do not promote, delete, or overwrite model versions, experiments, or artifacts without explicit authorization.
