---
name: grafana-dashboard-observability-review
description: Use when reviewing Grafana dashboards, panels, variables, datasource queries, alert rules, SLO views, and observability-as-code changes.
---

# Grafana Dashboard Observability Review

Use this workflow for Grafana and observability review:

1. Identify datasources, dashboard ownership, folder structure, provisioning flow, alert routing, and the services being observed.
2. Separate dashboard visualization issues, query correctness, alert quality, SLO semantics, cardinality risk, and rollout mechanics.
3. Check that panels answer operational questions with clear units, legends, thresholds, time ranges, and variable defaults.
4. Review PromQL, LogQL, SQL, or trace queries for label joins, aggregation windows, missing filters, and high-cardinality selectors.
5. Confirm alerts have actionable symptoms, severity, runbook links, deduplication labels, and safe notification routing.
6. Verify JSON/provisioning syntax and, when possible, render or query the dashboard against a real datasource.
7. Report unknown datasource behavior, untested panels, and any alert changes that need an on-call policy decision.

Do not add decorative panels or vanity metrics that do not improve diagnosis, ownership, or SLO tracking.
