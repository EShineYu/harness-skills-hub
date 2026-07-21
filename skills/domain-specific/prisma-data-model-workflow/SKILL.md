---
name: prisma-data-model-workflow
description: Use when designing, reviewing, or debugging Prisma schemas, migrations, generated clients, relations, transactions, query performance, seeding, or database compatibility.
---

# Prisma Data Model Workflow

Review Prisma changes across schema, migration, and runtime access:

1. Identify the database provider, Prisma version, schema models, generated client consumers, and deployment path.
2. Check model fields, relation ownership, referential actions, indexes, unique constraints, defaults, enums, and mapped names.
3. Inspect migrations for destructive changes, lock risk, expand-and-contract needs, seed data, and rollback constraints.
4. Compare generated client usage with intended query shape, transaction boundaries, pagination, includes/selects, and N+1 risk.
5. Validate with `prisma validate`, migration diff/status commands, generated client checks, and focused tests when available.
6. Report schema compatibility, data-migration assumptions, and runtime query risks separately.

Do not approve Prisma schema changes from model readability alone. Check the generated migration and callers.
