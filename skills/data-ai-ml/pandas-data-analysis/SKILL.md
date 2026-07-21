---
name: pandas-data-analysis
description: Use when inspecting, cleaning, transforming, joining, aggregating, validating, or summarizing tabular data with pandas.
---

# Pandas Data Analysis

Use pandas analysis in a way that keeps data provenance and transformation logic auditable:

1. Identify the input files, schemas, row counts, key columns, missing values, time zones, encodings, and expected output.
2. Load data with explicit dtypes, date parsing, null handling, and memory assumptions when they affect correctness.
3. Validate joins, filters, groupbys, pivots, and deduplication with row counts before and after each risky step.
4. Separate raw observations, computed metrics, and interpretation in the response or notebook.
5. Prefer vectorized, reproducible transformations over manual edits, screenshots, or one-off spreadsheet tweaks.
6. Save or report enough intermediate checks for another engineer to reproduce the result.

Do not infer business meaning from columns without confirming the source semantics.
