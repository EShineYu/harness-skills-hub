---
name: strapi-content-platform-development
description: Use when designing, reviewing, debugging, or maintaining Strapi applications, including content types, components, relations, lifecycle hooks, REST or GraphQL APIs, roles, permissions, plugins, data migration, and deployment.
---

# Strapi Content Platform Development

Use this workflow for Strapi work:

1. Identify the Strapi version, database, deployment environment, enabled plugins, content-type schema, API surface, authentication model, roles, permissions, and migration path.
2. Trace content types, components, relations, custom controllers or services, lifecycle hooks, validation, media handling, and public versus authenticated API behavior before changing the schema or endpoints.
3. Treat permissions and draft or publish state as part of every API change; verify that role changes do not expose records, private fields, media, or administration functions.
4. Make schema and data changes through the repository's established migration or deployment workflow, with backups and a rollback path for persisted content.
5. Verify the smallest affected endpoint and admin workflow, then report schema impact, permission impact, migration status, and environments not exercised.

Do not publish content, alter roles, permissions, media access, production schemas, or persisted records without explicit authorization.
