---
name: prisma-schema-evolution
description: Use when designing, reviewing, or debugging Prisma schema changes, migrations, generated clients, relation modeling, indexes, constraints, and database compatibility.
---

# Prisma Schema Evolution

Use this workflow for Prisma schema and migration changes:

1. Identify the database provider, existing schema, generated client consumers, migration history, and deployment path.
2. Review models, relations, referential actions, unique constraints, indexes, defaults, enums, and nullable fields.
3. Check whether data migration, backfill, compatibility window, or phased rollout is needed before applying schema changes.
4. Validate generated SQL for destructive changes, locks, table rewrites, and provider-specific behavior.
5. Run `prisma validate`, `prisma migrate diff`, `prisma migrate dev --create-only`, or project tests when available.
6. Report migration risk, affected queries, rollback limits, and exact validation commands used.

Do not assume the Prisma schema diff is safe until generated SQL and existing data shape have been checked.
