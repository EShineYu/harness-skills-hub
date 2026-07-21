---
name: prometheus-alerting-review
description: Use when designing, reviewing, or debugging Prometheus metrics, PromQL queries, recording rules, alerting rules, labels, scrape targets, SLOs, dashboards, or incident signals.
---

# Prometheus Alerting Review

Use Prometheus metrics and alerts as operational signals with explicit ownership:

1. Identify the service, metric source, labels, scrape path, retention, recording rules, and alert receiver.
2. Review PromQL for label cardinality, counter resets, rate windows, aggregation, missing-series behavior, and unit consistency.
3. Tie alerts to user impact, SLO burn, saturation, error budget, or actionable infrastructure symptoms.
4. Check `for` durations, severity labels, routing, silences, runbook links, dashboard panels, and paging thresholds.
5. Separate exploratory dashboards, durable recording rules, and paging alerts so noise does not become policy.
6. Validate query output against real or fixture metrics before changing alert thresholds.

Do not page on raw implementation metrics unless the alert explains impact, owner, and action.
