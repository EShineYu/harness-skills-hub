---
name: zod-schema-validation-review
description: Use when designing or reviewing Zod schemas, runtime validation boundaries, API payload parsing, form validation, and TypeScript inference.
---

# Zod Schema Validation Review

Use this workflow for Zod validation work:

1. Identify the trust boundary: user input, API response, environment variables, database records, messages, or configuration.
2. Keep runtime validation close to the boundary and keep domain types aligned with inferred schema types.
3. Review optional, nullable, defaulted, transformed, refined, and discriminated union fields for business meaning.
4. Prefer explicit parse results and actionable error handling over silent coercion or unchecked casts.
5. Check schema reuse for drift between frontend forms, backend handlers, tests, and generated contracts.
6. Verify with focused valid and invalid examples, plus the project's typecheck and related tests.

Do not use schemas only as TypeScript decoration when untrusted data is not actually parsed.
