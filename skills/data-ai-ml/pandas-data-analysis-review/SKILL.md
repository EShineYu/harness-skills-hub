---
name: pandas-data-analysis-review
description: Use when writing, reviewing, or debugging pandas data analysis, notebook transformations, ETL steps, joins, aggregations, time series, or data quality checks.
---

# Pandas Data Analysis Review

Use this workflow for pandas-heavy changes:

1. Identify the input data shape, schema assumptions, null policy, index meaning, and expected output.
2. Prefer explicit column selection, typed parsing, and named intermediate results for nontrivial transformations.
3. Check joins, groupby operations, pivots, resampling, timezone handling, sorting, and duplicate behavior.
4. Validate row counts, null counts, key cardinality, and representative edge cases before and after each risky step.
5. Run the smallest reproducible data sample or project test that proves the transformation.
6. Report assumptions, data checks performed, commands or notebooks run, and remaining data risks.

Do not treat a dataframe preview as proof of correctness. Verify counts, keys, and boundary cases.
