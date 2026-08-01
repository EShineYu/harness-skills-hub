---
name: drizzle-orm-schema-workflow
description: Use when designing, reviewing, or debugging Drizzle ORM schemas, migrations, relations, SQL queries, or TypeScript database access.
---

# Drizzle ORM Schema Workflow

Use this workflow for Drizzle ORM projects:

1. Identify the database dialect, Drizzle version, schema files, migration folder, generated SQL, and runtime connection layer.
2. Keep the TypeScript schema, migration SQL, and database behavior aligned; do not change one layer without checking the others.
3. Review column types, nullability, defaults, indexes, unique constraints, foreign keys, relation helpers, and transaction boundaries together.
4. Prefer explicit SQL or Drizzle query builders that preserve type safety and make joins, filters, and pagination behavior clear.
5. Verify schema changes with the project's migration command and the smallest realistic query or test that exercises the changed table.
6. Report any production data migration, dialect-specific SQL, or zero-downtime rollout assumption that was not verified.

Do not regenerate migrations casually; preserve existing migration history unless the task explicitly requires a new migration.
