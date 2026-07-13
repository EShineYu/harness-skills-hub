---
name: zod-schema-validation
description: Use when designing, reviewing, or debugging Zod schemas for TypeScript validation, API contracts, form parsing, environment validation, JSON Schema export, or runtime type safety.
---

# Zod Schema Validation

Use Zod to make runtime boundaries explicit without weakening TypeScript contracts:

1. Identify the untrusted boundary: API input, form data, environment variables, config, database payloads, or external services.
2. Read existing schema conventions, parse/safeParse usage, inferred types, error formatting, and any JSON Schema or OpenAPI export path.
3. Keep validation, transformation, defaults, and refinement rules explicit; avoid hiding business rules in broad catchall schemas.
4. Check optional, nullable, union, discriminated union, coercion, and async refinement behavior against real caller expectations.
5. Preserve useful validation errors for users, logs, tests, and API clients without leaking sensitive input.
6. Validate with focused unit tests or representative payloads, including invalid and edge-case examples.

Do not replace compile-time type checks with runtime schemas without proving where the runtime boundary exists.
