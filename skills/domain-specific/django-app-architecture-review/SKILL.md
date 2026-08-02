---
name: django-app-architecture-review
description: Use when reviewing Django apps, models, migrations, ORM queries, views, forms, admin, settings, transactions, and deployment-sensitive behavior.
---

# Django App Architecture Review

Use this workflow for Django application work:

1. Identify installed apps, settings modules, database backend, migration state, middleware, auth model, async usage, and deployment constraints.
2. Separate model design, migration safety, ORM query efficiency, view/form behavior, admin ergonomics, security settings, and compatibility risks.
3. Check transactions, indexes, constraints, `select_related` or `prefetch_related`, N+1 queries, and data migration reversibility.
4. Keep settings changes environment-aware and avoid hard-coded secrets, hostnames, or debug-only behavior.
5. Verify user-facing behavior with Django tests, management commands, migrations, or focused HTTP checks as appropriate.
6. Preserve backwards compatibility for public URLs, serializers, templates, and management commands unless migration is explicit.
7. Report unapplied migrations, data-backfill risks, permission gaps, and production-only assumptions.

Do not combine schema changes, data migrations, and behavior rewrites unless the rollout and rollback path are clear.
