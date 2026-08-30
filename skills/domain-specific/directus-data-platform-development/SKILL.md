---
name: directus-data-platform-development
description: Use when designing, reviewing, or maintaining Directus data models, permissions, APIs, and extensions.
---

# Directus Data Platform Development

1. Establish database ownership, source-of-truth schema migrations, data retention, and the consumers of each collection before changing Directus metadata or exposing an API.
2. Model collections, fields, relations, constraints, indexes, and display semantics around domain invariants rather than mirroring an unfinished UI form.
3. Specify roles and field-level permissions explicitly. Test anonymous, ordinary, privileged, and service identities against both allowed and denied reads and writes.
4. Treat generated REST and GraphQL APIs as contracts: version or coordinate breaking field changes, validate filters and pagination, and avoid exposing internal fields by default.
5. Export and review reproducible configuration alongside database migrations; validate upgraded schema, permissions, and rollback behavior in a non-production environment first.

Do not let a convenient admin UI bypass database constraints or authorization review.
