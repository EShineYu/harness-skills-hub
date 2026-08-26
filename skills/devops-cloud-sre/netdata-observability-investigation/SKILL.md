---
name: netdata-observability-investigation
description: Use when configuring or investigating Netdata metrics, health alarms, dashboards, collectors, or host and service incidents.
---

# Netdata Observability Investigation

Use this workflow for Netdata operations:

1. Establish the affected node, service, collector, metric family, dimensions, and incident time window.
2. Check collection health, timestamps, resolution, units, labels, and gaps before trusting a chart or alarm.
3. Correlate host saturation, application metrics, process/container signals, network activity, logs, and recent changes.
4. Keep alarms tied to an impact threshold, evaluation window, recipient, and actionable runbook; avoid alerting on symptoms alone.
5. Review retention, sampling, cardinality, permissions, and sensitive-data exposure when changing collectors or dashboards.
6. Validate a focused chart/query and alarm behavior with representative or live data, then report evidence and remaining gaps.

Do not treat absent Netdata data as proof that an event did not occur.
