---
name: vitest-unit-testing
description: Use when writing, reviewing, or debugging Vitest unit and component tests, mocks, fake timers, snapshots, coverage, test isolation, or Vite-powered test configuration.
---

# Vitest Unit Testing

Use Vitest to prove behavior with focused, maintainable tests:

1. Identify the behavior under test, public entry point, dependency boundaries, and expected observable result.
2. Prefer small tests that exercise real code paths; mock only external IO, time, randomness, network, or expensive boundaries.
3. Check `vi.mock`, spies, fake timers, snapshots, setup files, environment selection, and module isolation for leakage.
4. Keep assertions tied to user-visible behavior, API contracts, or stable domain outcomes instead of implementation trivia.
5. Validate with the narrowest Vitest command first, then the relevant suite or coverage command when risk justifies it.
6. Report flaky-test risks, uncovered branches, and any behavior that still needs integration or browser verification.

Do not add snapshots or broad mocks unless they make the tested contract clearer.
