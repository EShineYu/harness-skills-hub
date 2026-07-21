---
name: openapi-contract-review
description: Use when creating or reviewing OpenAPI contracts, API documentation, client/server compatibility, request schemas, response schemas, and versioning changes.
---

# OpenAPI Contract Review

Use this workflow for API contract work:

1. Locate the source of truth for routes, handlers, schemas, generated clients, and published docs.
2. Compare the OpenAPI document with actual request and response behavior.
3. Check required fields, nullable fields, enums, status codes, error shapes, auth requirements, pagination, idempotency, and backward compatibility.
4. Validate with the project's OpenAPI tooling when available.
5. Keep examples realistic and synchronized with schemas.
6. When changing contracts, state the client impact and migration path.

Do not treat generated documentation as correct until it is checked against the implementation or tests.
