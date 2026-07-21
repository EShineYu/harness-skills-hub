---
name: react-accessibility-performance-review
description: Use when reviewing React UI changes for accessibility, rendering performance, component state, hooks, forms, and user interaction quality.
---

# React Accessibility Performance Review

Use this workflow for React UI work:

1. Identify the user workflow, component boundaries, state ownership, rendering frequency, and supported viewports.
2. Check semantics, keyboard access, focus management, labels, error states, loading states, and screen-reader-visible meaning.
3. Review hooks for stable dependencies, stale closures, unnecessary effects, derived state, and avoidable re-renders.
4. Prefer simple component structure and native browser behavior before adding custom interaction logic.
5. Verify with the project's lint, typecheck, tests, and a real browser pass for the changed workflow when available.
6. Report tradeoffs separately for accessibility, performance, and visual behavior.

Do not optimize rendering by breaking semantics, focus behavior, or form correctness.
