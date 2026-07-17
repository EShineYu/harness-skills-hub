---
name: prometheus-alerting-slo-review
description: Use when authoring or reviewing Prometheus metrics, PromQL queries, recording rules, alerts, dashboards, service-level objectives, or incident-oriented observability changes.
---

# Prometheus Alerting SLO Review

Use this workflow for Prometheus observability changes:

1. Identify the service, user-visible objective, metric source, labels, scrape interval, and alert recipient.
2. Check metric type, label cardinality, counter resets, histogram buckets, and recording rule naming.
3. Review PromQL for correct range windows, aggregation labels, rate functions, joins, and absent data behavior.
4. Tie alerts to symptoms, severity, runbooks, paging policy, and SLO/error-budget impact.
5. Validate rules with `promtool check rules`, local query evaluation, or the project's monitoring tests when available.
6. Report the operational signal, expected false positives, verification command, and rollout risk.

Do not page on raw resource saturation unless it maps to user impact or an actionable failure mode.
