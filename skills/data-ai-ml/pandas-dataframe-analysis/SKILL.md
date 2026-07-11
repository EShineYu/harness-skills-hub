---
name: pandas-dataframe-analysis
description: Use when inspecting, cleaning, joining, aggregating, validating, or explaining pandas DataFrame workflows, notebooks, CSV/Parquet inputs, or data-quality anomalies.
---

# Pandas DataFrame Analysis

Ground dataframe work in the actual data shape:

1. Inspect columns, dtypes, nulls, duplicate keys, row counts, and sample records before changing transformations.
2. Keep filtering, joins, grouping, timezone handling, and numeric conversions explicit.
3. Preserve source data and write intermediate checks for high-risk transformations.
4. Prefer vectorized pandas operations unless readability or correctness requires another approach.
5. Validate outputs with shape checks, invariants, and focused examples from the dataset.
6. Report assumptions, excluded rows, changed metrics, and reproducible commands.

Do not infer data semantics from column names alone.
