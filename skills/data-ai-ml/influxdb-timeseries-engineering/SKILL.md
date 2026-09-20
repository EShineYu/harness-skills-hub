---
name: influxdb-timeseries-engineering
description: Use when designing, reviewing, debugging, or operating InfluxDB time-series schemas, writes, queries, retention, downsampling, and observability.
---

# InfluxDB Time-Series Engineering

1. Define measurement semantics, tags versus fields, timestamp precision, cardinality budget, retention, downsampling, and query consumers before changing a schema.
2. Keep tokens and organization/bucket permissions scoped; separate telemetry tenants and redact sensitive labels before writes or logs.
3. Make batching, ordering, deduplication, backpressure, write retries, query time ranges, and Flux/SQL compatibility explicit for each pipeline.
4. Diagnose gaps and slow queries with write responses, series/cardinality metrics, shard or partition health, query plans, and representative time windows.
5. Validate schema changes with replayed samples, retention and restore tests, dashboard checks, and alert thresholds for ingestion lag and cardinality growth.

Do not use unbounded user or request IDs as tags, retry non-idempotent writes without deduplication, or delete retention data before confirming recovery requirements.
