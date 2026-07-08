---
name: postgres-schema-migration-review
description: Use when reviewing PostgreSQL schema changes, migrations, indexes, constraints, query plans, transaction safety, locks, backfills, extensions, or production database rollout plans.
---

# Postgres Schema Migration Review

Review database changes for correctness and operational safety:

1. Identify the affected tables, row counts, dependencies, queries, and application release order.
2. Check DDL locks, transaction scope, constraint validation, index creation mode, default values, and backfill strategy.
3. Validate query impact with `EXPLAIN`, representative predicates, and index selectivity when possible.
4. Prefer expand-and-contract migrations for breaking schema changes.
5. Plan rollback and data repair steps separately from forward migration.
6. Confirm migration tooling, connection role, timeout settings, and maintenance window assumptions.
7. Report the exact risk, expected lock behavior, and verification evidence.

Do not assume small SQL diffs are safe on large production tables.
