---
name: graphql-api-schema-review
description: Use when reviewing GraphQL schemas, resolvers, operations, federation boundaries, pagination, deprecations, or API contract changes.
---

# GraphQL API Schema Review

Use this workflow for GraphQL API work:

1. Identify the schema ownership boundary, clients, resolvers, generated types, and compatibility requirements.
2. Review field names, nullability, arguments, enum values, input objects, deprecations, and pagination patterns as a contract.
3. Check resolver behavior for authorization, batching, N+1 queries, partial failures, and error shape consistency.
4. Prefer additive schema evolution; call out breaking changes and required client migrations explicitly.
5. Verify with schema validation, code generation, representative operations, and related resolver tests when available.
6. Report contract changes separately from implementation changes.

Do not approve schema changes without considering existing clients and generated type consumers.
