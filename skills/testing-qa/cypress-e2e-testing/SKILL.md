---
name: cypress-e2e-testing
description: Use when writing, reviewing, or debugging Cypress end-to-end and component tests, browser flows, selectors, fixtures, intercepts, flake, CI runs, screenshots, videos, or test isolation.
---

# Cypress E2E Testing

Use Cypress to verify user-observable browser behavior with stable test boundaries:

1. Identify the critical user flow, app route, setup data, browser state, and assertion that proves the behavior.
2. Prefer resilient selectors, deterministic fixtures, and targeted `cy.intercept()` usage over timing sleeps or brittle DOM traversal.
3. Check command chaining, retries, custom commands, sessions, viewport, network stubs, and test isolation for hidden coupling.
4. Keep component tests focused on rendered behavior and end-to-end tests focused on integrated workflows.
5. In CI, preserve screenshots, videos, browser versions, shard strategy, retries, and failure artifacts.
6. Re-run the narrow spec first, then the relevant suite when risk or shared helpers justify it.

Do not mask product bugs by broad stubbing or unconditional retries without recording the remaining risk.
