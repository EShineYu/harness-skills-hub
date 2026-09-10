---
name: dvc-data-versioning
description: Use when versioning data, models, or pipelines with DVC, including remotes, stages, params, metrics, experiments, reproducibility, and storage operations.
---

# DVC Data Versioning

Use this workflow for DVC projects:

1. Map Git revisions, DVC-tracked artifacts, stage inputs and outputs, parameter files, metrics, plots, remotes, and data ownership before changing a pipeline.
2. Make stages reproducible with explicit commands, dependencies, outputs, parameters, environment assumptions, and deterministic seeds where applicable.
3. Confirm the remote's scope, credentials, encryption, retention, and concurrency behavior before pushing, pulling, garbage collecting, or sharing large artifacts.
4. Compare experiments through declared metrics and artifacts; distinguish code, parameter, data, and environment changes when interpreting results.
5. Validate a representative repro or stage run, then record the Git revision, DVC lock state, remote action, and artifacts checked.

Do not run destructive cache or remote cleanup until retention, shared references, and recovery steps are confirmed.
