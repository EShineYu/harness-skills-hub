---
name: duckdb-analytics-review
description: Use when building, reviewing, or debugging DuckDB analytical SQL and pipelines over local files, data frames, extensions, or persisted databases.
---

# DuckDB Analytics Review

Use this workflow for DuckDB changes:

1. Identify the DuckDB version, client, database lifetime, extensions, source files, formats, and expected analytical result before changing SQL or code.
2. Inspect schemas, types, nullability, joins, filters, window functions, aggregations, and file partitioning for correctness and portability.
3. Check predicate and projection pushdown, materialization, memory behavior, concurrency, and deterministic ordering where performance or reproducibility matters.
4. Use `EXPLAIN` or `EXPLAIN ANALYZE` and representative data to test the smallest performance or correctness hypothesis.
5. Verify through the real CLI or client path, including CSV/Parquet and pandas integrations when used, and report untested scale or extension risk.
