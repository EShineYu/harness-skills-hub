---
name: dagster-data-asset-orchestration
description: Use when designing, reviewing, or operating Dagster assets, asset checks, jobs, schedules, sensors, partitions, resources, backfills, or data-lineage workflows.
---

# Dagster Data Asset Orchestration

1. Define assets by durable business data, with explicit owners, upstream dependencies, freshness expectations, partitions, and materialization boundaries.
2. Put connections, credentials, and environment-specific settings in resources; keep asset code deterministic, observable, and safe to retry.
3. Add asset checks for schema, volume, freshness, and business invariants, and define whether a failed check blocks downstream work.
4. Review schedules, sensors, run queues, concurrency, retries, backfills, and idempotency together so automation cannot duplicate side effects.
5. Validate lineage and representative partitions in a non-production environment before a broad materialization or backfill.
6. Report run IDs, selected assets, check results, skipped partitions, failure effects, and a safe replay or rollback procedure.

Never launch a non-idempotent backfill without confirming the target partition set and its external side effects.
