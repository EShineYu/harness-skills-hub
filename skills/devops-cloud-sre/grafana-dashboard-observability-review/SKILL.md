---
name: grafana-dashboard-observability-review
description: Use when designing or reviewing Grafana dashboards, panels, alert links, datasource queries, variables, annotations, SLO views, or incident investigation screens.
---

# Grafana Dashboard Observability Review

Review dashboards as operational decision surfaces:

1. Identify the service, audience, datasource, query language, variables, time range, and incident workflow.
2. Tie panels to user impact, SLOs, saturation, errors, latency, traffic, cost, or release health.
3. Check query correctness, label cardinality, unit consistency, aggregation windows, null handling, and panel transformations.
4. Keep dashboard variables bounded and meaningful; avoid combinatorial filters that make panels slow or empty.
5. Link panels to alerts, runbooks, traces, logs, deployments, and ownership metadata when available.
6. Validate the dashboard against real or representative data across normal, degraded, and empty states.
7. Review JSON/provisioning diffs for accidental UID, datasource, folder, and permission churn.

Do not treat a visually dense dashboard as useful unless each panel supports a concrete operator decision.
