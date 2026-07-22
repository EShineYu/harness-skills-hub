---
name: airflow-dag-pipeline-review
description: Use when reviewing Apache Airflow DAGs, task idempotency, schedules, sensors, retries, backfills, datasets, XCom usage, and data-pipeline operations.
---

# Airflow DAG Pipeline Review

Use this workflow for Airflow DAG and data-pipeline work:

1. Identify Airflow version, executor, DAG parse path, schedule, catchup policy, pools, connections, variables, and deployment flow.
2. Separate DAG parse errors, task idempotency, dependency ordering, retry policy, backfill safety, sensor behavior, and data-quality checks.
3. Prefer deterministic tasks with explicit inputs, bounded outputs, safe retries, and clear ownership metadata.
4. Check large XCom payloads, dynamic task mapping, timezone handling, dataset triggers, SLA or alert semantics, and concurrency limits.
5. Keep secrets in connections or secret backends, not DAG source code or logs.
6. Verify with DAG parsing, targeted unit tests, `airflow dags test`, or the repository's CI command when available.
7. Report untested backfills, non-idempotent side effects, missing data contracts, and operational runbook gaps.

Do not change schedules, catchup, or retry behavior without explaining downstream data freshness and cost impact.
