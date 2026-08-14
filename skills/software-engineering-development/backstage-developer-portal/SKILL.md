---
name: backstage-developer-portal
description: Use when designing, reviewing, or debugging Backstage developer portals, software catalog entities, templates, plugins, integrations, ownership, or platform-engineering workflows.
---

# Backstage Developer Portal

Use this workflow for Backstage work:

1. Identify the Backstage version, deployment model, authentication boundary, catalog providers, ownership model, and affected plugins before changing configuration or code.
2. Trace entity ingestion from source repositories through catalog processing, relations, permissions, search indexing, and the rendered developer experience.
3. Keep catalog metadata accurate and minimal: stable entity references, explicit ownership, lifecycle, system, domain, APIs, and dependency relations.
4. Review templates and scaffolder actions for repository access, secrets handling, generated ownership, idempotency, and a clear recovery path after partial provisioning.
5. Verify plugin compatibility, backend-to-frontend API contracts, authorization policies, and integration credentials in the smallest realistic environment.
6. Report stale catalog data, ambiguous ownership, permission gaps, source-control side effects, and unverified production assumptions separately.

Do not create repositories, change catalog ownership, or enable third-party plugins without explicit authorization.
