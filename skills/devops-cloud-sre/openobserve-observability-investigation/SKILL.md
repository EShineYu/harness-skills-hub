---
name: openobserve-observability-investigation
description: Use when designing, operating, or troubleshooting OpenObserve ingestion, logs, metrics, traces, pipelines, alerts, retention, and SLO workflows.
---

# OpenObserve Observability Investigation

Use this workflow for OpenObserve work:

1. Map the organization, stream, ingestion protocol, schema, index strategy, retention tier, query path, alert, and owner before changing telemetry.
2. Check timestamps, field types, cardinality, partitioning, compression, pipelines, batching, backpressure, and resource limits with representative events.
3. Trace an incident from source to stored record, query, dashboard, alert, and notification; distinguish missing ingestion, query filtering, and alert-evaluation failures.
4. Validate authentication, tenant isolation, roles, API tokens, redaction, and retention or deletion behavior without exposing payloads or secrets.
5. Measure ingest and query latency, error or drop counts, storage growth, alert delay, and recovery behavior; document rollback and data-loss trade-offs.

Do not treat a healthy OpenObserve process as proof that telemetry is complete end to end.
