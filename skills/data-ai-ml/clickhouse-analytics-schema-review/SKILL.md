---
name: clickhouse-analytics-schema-review
description: Use when designing, debugging, or optimizing ClickHouse analytics schemas, ingestion tables, materialized views, partition keys, ordering keys, TTLs, joins, aggregations, and query performance.
---

# ClickHouse Analytics Schema Review

Use this workflow for ClickHouse work:

1. Identify the ClickHouse version, table engines, partition keys, ordering keys, codecs, TTLs, materialized views, and query patterns.
2. Separate ingestion latency, storage layout, query pruning, aggregation correctness, join cost, and operational maintenance.
3. Prefer schema and query changes backed by representative `EXPLAIN`, system table evidence, or sampled production-like data.
4. Check cardinality, primary-key prefix utility, partition granularity, mutation cost, and materialized-view backfill behavior.
5. Keep analytical correctness explicit when using approximations, sampling, late-arriving data, or deduplication engines.
6. Validate with targeted queries before suggesting broad repartitioning or table rebuilds.
7. Report changed storage, retention, backfill, query latency, and migration risks.

Do not recommend destructive migrations without a reversible plan and row-count validation.
