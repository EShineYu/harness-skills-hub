---
name: prisma-schema-workflow
description: Use when designing, reviewing, or debugging Prisma schemas, migrations, generated clients, relation modeling, query behavior, seed data, or database workflow changes.
---

# Prisma Schema Workflow

Treat Prisma changes as schema and runtime contract changes:

1. Identify the Prisma version, datasource, generator, schema files, migration history, and target database.
2. Check model names, relation ownership, indexes, constraints, defaults, nullability, and enum compatibility.
3. Separate schema edits, generated client updates, migration files, seed data, and application query changes.
4. Verify migration safety against existing data before changing production-facing models.
5. Run the relevant Prisma command and focused app tests or database checks.
6. Report migration impact, generated artifacts, data risk, and rollback considerations.

Do not edit `schema.prisma` without deciding how the database migration will be applied.
