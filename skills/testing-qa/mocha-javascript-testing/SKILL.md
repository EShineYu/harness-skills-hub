---
name: mocha-javascript-testing
description: Use when designing, writing, reviewing, or debugging Mocha tests for Node.js or browser JavaScript, including hooks, async behavior, fixtures, reporters, and coverage.
---

# Mocha JavaScript Testing

1. Define the behavior, boundaries, fixtures, environment, and failure signal before choosing suites, hooks, assertions, or reporters.
2. Keep tests deterministic and isolated; reset shared state, control time and randomness, and avoid hidden network or filesystem dependencies.
3. Handle asynchronous tests with one clear completion contract—returned promises, `async` functions, or callbacks—and enforce timeouts intentionally.
4. Use hooks for narrowly scoped setup and cleanup; prefer explicit fixtures and table-driven cases for edge conditions and regression coverage.
5. Run focused tests first, then the full suite with the project's reporter and coverage settings; preserve failure output and distinguish product bugs from test harness bugs.

Do not mix callback completion with promise completion, swallow assertion failures, or make retries hide flaky tests.
