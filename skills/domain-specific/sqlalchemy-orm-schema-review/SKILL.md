---
name: sqlalchemy-orm-schema-review
description: Use when designing, reviewing, or debugging SQLAlchemy ORM models, sessions, relationships, queries, schema changes, loader behavior, transactions, or async database access.
---

# SQLAlchemy ORM Schema Review

Review SQLAlchemy changes for database correctness and predictable I/O:

1. Identify the SQLAlchemy version, database dialect, synchronous or asynchronous architecture, migration tool, and the affected model and query paths.
2. Check primary and foreign keys, nullability, uniqueness, indexes, defaults, constraints, relationship ownership, cascades, and schema migration compatibility.
3. Review session scope, transaction boundaries, flush and commit behavior, rollback handling, connection lifetime, and retry assumptions.
4. Make loader strategy explicit for collections and relationships; inspect generated queries for N+1 reads, unintended lazy I/O, lock behavior, and pagination consistency.
5. Validate the changed query and migration against a representative database state and report any data, locking, or rollout risk.

Do not rely on ORM object access to imply that a query is safe, bounded, or valid for asynchronous execution.
