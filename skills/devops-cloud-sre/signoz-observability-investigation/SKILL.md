---
name: signoz-observability-investigation
description: Use when configuring, reviewing, or investigating SigNoz logs, metrics, traces, OpenTelemetry telemetry, alerts, dashboards, or service incidents.
---

# SigNoz Observability Investigation

Use this workflow for SigNoz operations:

1. Identify the service, deployment, OpenTelemetry SDK or collector path, environment, signal type, and incident window.
2. Verify resource attributes, service names, trace context propagation, sampling, timestamps, and label cardinality before trusting queries or dashboards.
3. Start from the affected user journey and correlate errors, latency, throughput, traces, logs, infrastructure signals, and recent releases.
4. Keep alert conditions tied to a clear owner, impact threshold, evaluation window, routing path, and actionable runbook.
5. Review retention, ingestion cost, PII handling, access controls, and schema changes when changing telemetry collection.
6. Validate a focused query, trace-to-log correlation, and alert behavior against representative or live data when available.
7. Report the observed evidence, time range, telemetry gaps, query assumptions, and unverified incident hypotheses.

Do not treat missing telemetry as proof that a request or failure did not occur.
