---
name: cypress-e2e-test-maintenance
description: Use when maintaining Cypress end-to-end tests, selectors, fixtures, network stubs, retries, screenshots, videos, and CI browser test stability.
---

# Cypress E2E Test Maintenance

Use this workflow for Cypress browser-test work:

1. Identify the app start command, Cypress config, browser matrix, base URL, test data, fixtures, and CI execution path.
2. Separate product regressions from test flakiness, timing assumptions, selector drift, fixture drift, and network stub mismatch.
3. Prefer user-visible selectors or stable testing attributes over brittle CSS or DOM-position selectors.
4. Keep test setup deterministic: seed data, intercept network calls intentionally, and avoid hidden dependencies on prior specs.
5. Use screenshots, videos, traces, and command logs to explain failures before editing tests.
6. Verify the narrow spec locally when possible, then run the affected CI-compatible Cypress command.
7. Report skipped browsers, quarantined specs, and any product bug found while stabilizing tests.

Do not mask real user-facing failures by adding retries, waits, or looser assertions without evidence.
