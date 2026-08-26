---
name: prefect-data-pipeline-orchestration
description: Use when designing, reviewing, or operating Prefect flows, tasks, deployments, work pools, retries, and data-pipeline observability.
---

# Prefect Data Pipeline Orchestration

Use this workflow for Prefect pipelines:

1. Map flow/task boundaries, inputs, outputs, idempotency, ownership, schedules, and failure consequences.
2. Set explicit timeouts, retry/backoff policy, concurrency limits, caching, and result persistence for each side-effecting task.
3. Separate deployment configuration from code; verify work pools, workers, infrastructure, secrets, and environment parity.
4. Instrument task state, run duration, retries, data quality checks, and lineage so failures are diagnosable.
5. Test a representative flow with isolated fixtures, including cancellation, restart, partial failure, and backfill behavior.
6. Report run IDs, state transitions, evidence, skipped checks, and safe rollback or replay steps.

Never replay a non-idempotent flow without confirming its side effects and deduplication strategy.
