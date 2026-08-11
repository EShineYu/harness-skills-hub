---
name: huggingface-datasets-pipeline
description: Use when loading, inspecting, transforming, evaluating, or publishing Hugging Face Datasets, including dataset revisions, configs, splits, features, streaming, caching, preprocessing, and reproducibility.
---

# Hugging Face Datasets Pipeline

Use this workflow for dataset pipeline changes:

1. Identify the dataset repository, pinned revision, configuration, splits, license, data access restrictions, expected schema, and downstream consumer.
2. Inspect feature types, stable record identifiers, split boundaries, missing values, label distribution, leakage risk, and sensitive-data handling before transforming records.
3. Keep `map`, `filter`, batching, sharding, streaming, cache behavior, and random seeds explicit so the pipeline can be reproduced at the intended scale.
4. Validate schema and row-count expectations on a representative sample, then check the full affected split or streaming path where feasible.
5. Record revision, transform parameters, metrics, artifacts, and any sampling, licensing, or scale limitation that changes confidence in the result.

Do not treat a mutable dataset default revision or a sampled result as a reproducible training input.
