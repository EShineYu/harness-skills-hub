---
name: typescript-strict-migration
description: Use when migrating, repairing, or reviewing TypeScript projects for stricter compiler options, safer types, tsconfig changes, declaration files, or large type-error cleanup.
---

# TypeScript Strict Migration

Use this workflow for TypeScript type-safety work:

1. Identify the runtime behavior, public API surface, compiler options, package boundaries, and existing `tsconfig` inheritance.
2. Categorize errors by root cause: nullable values, implicit `any`, unsafe assertions, incorrect generics, module resolution, declarations, or library version drift.
3. Prefer making invalid states unrepresentable with precise types, narrowing, discriminated unions, and typed adapters at boundaries.
4. Keep runtime behavior unchanged unless the type error exposes a real bug; call out any behavior change explicitly.
5. Migrate incrementally by package, directory, or error class, and avoid broad suppressions such as blanket `any`, `as unknown as`, or disabled strictness.
6. Verify with the project's typecheck command and the narrowest related tests.
7. Report remaining suppressed errors, risky assertions, and follow-up migration boundaries.

Do not silence compiler errors unless there is a documented boundary and a plan to remove the suppression.
