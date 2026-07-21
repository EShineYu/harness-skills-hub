---
name: react-hook-form-review
description: Use when designing, reviewing, or debugging React Hook Form forms, validation schemas, controlled components, field arrays, default values, reset behavior, errors, submissions, or performance.
---

# React Hook Form Review

Use React Hook Form as a form-state boundary with explicit validation and submission contracts:

1. Identify the form owner, field model, default values, resolver or validation rules, submit path, and error display contract.
2. Review controlled versus uncontrolled fields, `Controller` usage, field arrays, nested names, watched values, and reset semantics together.
3. Keep schema validation, UI validation messages, server errors, and disabled/loading states aligned.
4. Check rerender pressure, memoization needs, async validation, dependent fields, and dirty/touched state behavior.
5. Trace submission idempotency, optimistic UI, cancellation, duplicate submit prevention, and API error mapping.
6. Verify with focused component tests or browser flows that cover defaults, invalid input, valid submit, and server error cases.

Do not add ad hoc local state that duplicates React Hook Form state without a clear synchronization rule.
