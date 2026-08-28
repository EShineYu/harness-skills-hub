---
name: apache-superset-data-exploration
description: Use when building, reviewing, or troubleshooting Apache Superset datasets, SQL queries, charts, dashboards, permissions, or embedded analytics.
---

# Apache Superset Data Exploration

1. Identify the database engine, dataset or virtual dataset, semantic metrics, time grain, row-level security, dashboard audience, and freshness needs.
2. Review generated SQL, joins, filters, null handling, time zones, aggregation grain, and database permissions before judging a chart or metric.
3. Tune dashboard performance with bounded filters, query caching, async jobs, result limits, and database-side indexes without changing business meaning.
4. Check dataset ownership, roles, database access, SQL Lab permissions, guest or embedded tokens, and export paths for sensitive data exposure.
5. Validate representative charts and dashboards against source queries, empty and error states, refresh behavior, and operational logs.

Do not publish a dashboard as correct solely because it renders; reconcile its metric definitions and access policy with the data owner.
