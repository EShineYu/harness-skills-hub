---
name: metabase-analytics-dashboard-development
description: Use when designing, reviewing, debugging, or operating Metabase models, questions, dashboards, permissions, SQL, alerts, and embeds.
---

# Metabase Analytics Dashboard Development

1. Define metric ownership, source tables, grain, time zone, filters, freshness, and the intended audience before building a question or dashboard.
2. Scope database permissions, collections, groups, row/column security, embedding tokens, and query parameters; never place secrets in dashboard URLs or SQL.
3. Make joins, aggregations, null handling, date boundaries, caching, native SQL parameters, and model dependencies explicit and reviewable.
4. Reproduce discrepancies with the same database snapshot, permissions, filters, timezone, and generated SQL; compare results with an independent query.
5. Validate dashboards with representative users, slow-query and freshness monitoring, alert delivery tests, and versioned rollback notes for model changes.

Do not publish unvalidated metrics as authoritative, grant broad database access to simplify a chart, or embed dashboards without reviewing parameter and row-level security.
