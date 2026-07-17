---
name: vitest-unit-testing
description: Use when adding, repairing, or reviewing JavaScript or TypeScript unit tests with Vitest, including mocks, snapshots, coverage, async behavior, and fast feedback loops.
---

# Vitest Unit Testing

Use this workflow for Vitest-based test work:

1. Identify the behavior under test, public API, framework adapter, and existing test conventions.
2. Prefer focused tests that exercise observable behavior instead of implementation details.
3. Use Vitest primitives consistently: `describe`, `it`, `expect`, `vi.fn`, `vi.mock`, fake timers, fixtures, and snapshots only when they add signal.
4. Check async code, module mocking, environment setup, and cleanup so tests remain deterministic and isolated.
5. Run the narrowest relevant Vitest command first, then expand to related suites or coverage when risk warrants it.
6. Report the failing case fixed or behavior covered, command used, and any untested edge cases.

Do not add broad snapshots or brittle mocks when a smaller behavioral assertion would prove the same contract.
