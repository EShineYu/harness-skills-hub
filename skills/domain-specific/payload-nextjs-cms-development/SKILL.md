---
name: payload-nextjs-cms-development
description: Use when designing, reviewing, debugging, or operating Payload CMS with Next.js, including collections, fields, access control, hooks, auth, drafts, migrations, APIs, and admin customization.
---

# Payload Next.js CMS Development

1. Model collections, globals, fields, relations, localization, uploads, versions, and lifecycle states from the domain and content ownership rather than from the initial admin UI.
2. Define access control at every operation and tenant boundary; distinguish request identity, API scope, field visibility, and server-side code paths that may bypass collection access.
3. Make hooks, transactions, background side effects, migrations, schema evolution, cache invalidation, and draft-to-publish behavior explicit and idempotent.
4. Protect authentication, session cookies, CSRF behavior, upload handling, rich-text content, and external integrations; redact PII and credentials from logs and error responses.
5. Validate admin UI, REST or GraphQL contracts, access-denied cases, versioning, migration rollback, and deployed database behavior with representative content before release.

Do not use broad access functions as a convenience, trust client-supplied ownership fields, or publish a schema change without a compatible data migration and rollback path.
