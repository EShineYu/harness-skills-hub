---
name: loki-log-investigation
description: Use when investigating incidents or debugging services with Grafana Loki, LogQL, log labels, parsers, metric queries, query performance, or missing log streams.
---

# Loki Log Investigation

Use this workflow for reproducible Loki investigations:

1. Define the incident window, timezone, tenant, environment, service, deployment, and correlation identifiers before querying.
2. Start with selective stream labels, then apply line filters and parsers. Avoid high-cardinality or unbounded selectors.
3. Validate parser errors and label extraction before aggregating; preserve the raw log line needed to support each conclusion.
4. Compare failures with a known-good window or cohort and correlate changes with deployments, alerts, traces, or infrastructure events.
5. Use metric queries only after the underlying log selection is correct; record query range, step, limits, and sampling assumptions.
6. Report the exact LogQL, datasource or tenant, timestamps, evidence, ruled-out hypotheses, gaps, and next diagnostic action.

Do not infer that an event did not occur merely because one Loki query returned no matching lines.
