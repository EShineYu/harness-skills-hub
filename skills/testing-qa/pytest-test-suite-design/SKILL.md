---
name: pytest-test-suite-design
description: Use when designing, reviewing, debugging, or refactoring pytest suites, fixtures, parametrization, marks, plugins, flaky tests, async tests, or Python regression coverage.
---

# Pytest Test Suite Design

Shape pytest coverage around observable behavior:

1. State the behavior or regression each test protects.
2. Choose the narrowest useful boundary: pure unit, integration, CLI, HTTP, database, or end-to-end.
3. Use fixtures for stable setup and cleanup, not hidden assertions or shared mutable state.
4. Prefer parametrization for meaningful input classes over copy-pasted test bodies.
5. Isolate flaky sources: time, randomness, networking, ordering, global state, and async scheduling.
6. Run the focused node id first, then the relevant broader suite when risk justifies it.
7. Report failing assertion, root cause, changed coverage, and remaining gaps.

Do not add tests that only mirror implementation details or pass without proving behavior.
