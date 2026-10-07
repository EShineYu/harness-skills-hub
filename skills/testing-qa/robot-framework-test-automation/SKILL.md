---
name: robot-framework-test-automation
description: Use when designing, reviewing, or maintaining keyword-driven acceptance and regression tests with Robot Framework.
---

# Robot Framework Test Automation

1. Express business-facing intent through clear user keywords while keeping browser, API, and data-access details in focused resource libraries.
2. Make setup, teardown, test data, timeouts, retries, and external dependencies explicit so failures remain isolated and reproducible.
3. Prefer deterministic assertions and independently runnable tests; avoid order-dependent suites and hidden mutable global state.
4. Capture useful diagnostics on failure without exposing secrets, personal data, or session tokens in logs and reports.
5. Run the affected suite first, then related regression suites, and distinguish test-environment failures from product defects.

Do not add retries solely to hide flaky behavior; identify the source of nondeterminism.
