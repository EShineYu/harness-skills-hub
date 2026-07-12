---
name: pytest-python-testing
description: Use when writing, reviewing, or debugging pytest tests, fixtures, parametrization, monkeypatching, temporary files, async tests, coverage, flaky failures, or Python test configuration.
---

# Pytest Python Testing

Use pytest to prove behavior at the right boundary:

1. Identify the behavior under test, public entry point, dependencies, and expected observable result.
2. Prefer focused tests with real code paths; mock only external IO, time, randomness, network, or expensive boundaries.
3. Check fixture scope, parametrization, markers, monkeypatching, temp paths, async plugins, and test isolation for leakage.
4. Keep assertions tied to API contracts, domain outcomes, files, logs, or user-visible behavior instead of implementation trivia.
5. Validate with the narrowest `pytest` node id first, then the relevant package or coverage command when risk justifies it.
6. Report flaky-test risk, uncovered branches, and behavior that still needs integration or live-system verification.

Do not add broad mocks that make the test pass while bypassing the behavior being protected.
