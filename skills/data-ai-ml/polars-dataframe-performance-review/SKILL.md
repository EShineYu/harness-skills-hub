---
name: polars-dataframe-performance-review
description: Use when building, repairing, or reviewing Polars dataframe pipelines, lazy queries, joins, aggregations, IO, memory use, schema handling, or Python/Rust data performance.
---

# Polars Dataframe Performance Review

Use this workflow for Polars data work:

1. Identify data size, schema, file formats, execution mode, memory constraints, and correctness checks.
2. Prefer lazy queries, predicate pushdown, projection pruning, streaming, and typed expressions when they fit the workload.
3. Review joins, group-bys, window functions, null handling, categorical data, time zones, and ordering assumptions.
4. Avoid row-wise Python loops and eager materialization unless the data size and reason are explicit.
5. Validate pipeline results against representative samples, edge cases, and aggregate invariants before optimizing.
6. Measure performance with a reproducible command or benchmark when claiming speed or memory improvement.
7. Report correctness coverage, performance evidence, and remaining data-quality assumptions.

Do not trade away correctness for speed without making the accepted data risk explicit.
