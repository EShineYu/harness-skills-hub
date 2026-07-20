---
name: openapi-contract-review
description: Use when creating, reviewing, or debugging OpenAPI specifications, API contracts, schema compatibility, generated clients, or documentation drift.
---

# OpenAPI Contract Review

Review OpenAPI work as an executable contract between producers, consumers, docs, and generated code:

1. Identify the target OpenAPI version, changed paths, operations, schemas, parameters, responses, auth schemes, and servers.
2. Check backward compatibility for required fields, enum changes, response shapes, status codes, pagination, nullability, and error contracts.
3. Verify examples against schemas and ensure generated clients or SDKs can represent the documented request and response types.
4. Look for documentation drift between route handlers, validation code, tests, and the OpenAPI document.
5. Validate with the project OpenAPI linter, schema validator, generated-client build, or focused HTTP smoke checks when available.
6. Report compatibility risk separately from documentation polish.

Do not approve an API contract change based only on Markdown readability.
