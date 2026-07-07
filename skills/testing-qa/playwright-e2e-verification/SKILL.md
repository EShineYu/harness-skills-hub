---
name: playwright-e2e-verification
description: Use when validating frontend behavior with Playwright, browser automation, screenshots, accessibility checks, or end-to-end user flows.
---

# Playwright E2E Verification

Use Playwright as a real browser verification surface:

1. Start or locate the application server and record its URL.
2. Test the user flow through visible UI, not only network calls.
3. Use stable selectors when available; otherwise use accessible names and roles.
4. Capture screenshots or traces when layout, rendering, or timing matters.
5. Verify desktop and mobile viewports for responsive work.
6. Keep generated tests focused on user behavior and avoid brittle sleeps.
7. Report what browser flow passed and what was not covered.

If the app cannot run, state the missing condition instead of claiming E2E validation.
