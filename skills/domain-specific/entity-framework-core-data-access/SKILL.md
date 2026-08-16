---
name: entity-framework-core-data-access
description: Use when designing, reviewing, debugging, or migrating Entity Framework Core models, queries, DbContexts, relationships, transactions, and database access in .NET applications.
---

# Entity Framework Core Data Access

Review Entity Framework Core work from model configuration to database behavior:

1. Identify the EF Core version, database provider, DbContext lifetime, migrations, affected entities, and query paths.
2. Check keys, relationships, nullability, indexes, constraints, concurrency tokens, owned types, and migration compatibility with existing data.
3. Make query shape explicit: projection, tracking, includes, pagination, async usage, generated SQL, and transaction boundaries.
4. Inspect for N+1 reads, unintended client evaluation, unbounded result sets, retry assumptions, and provider-specific behavior.
5. Validate changed migrations and queries against a representative database state, then report data-loss, locking, and rollout risk.

Do not assume a LINQ query is safe or portable without checking the generated database operation.
