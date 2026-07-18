---
name: tailwind-responsive-ui-review
description: Use when designing, implementing, or reviewing Tailwind CSS interfaces, responsive layouts, design tokens, component states, accessibility, or utility-class refactors.
---

# Tailwind Responsive UI Review

Use this workflow for Tailwind UI work:

1. Identify the target users, existing design system, breakpoints, theme tokens, component states, and supported browsers.
2. Keep layout behavior explicit with stable spacing, sizing, wrapping, grid, flex, and container constraints.
3. Use project tokens and reusable component patterns before adding new colors, shadows, variants, or one-off utilities.
4. Check interactive states, focus styles, contrast, reduced motion, dark mode, and content overflow across viewports.
5. Prefer readable class organization and local composition over global CSS escape hatches unless the pattern is shared.
6. Verify with the project's build, visual review, screenshots, or browser flow when UI behavior changes.
7. Report affected components, responsive risks, accessibility checks, and any intentionally deferred polish.

Do not ship a layout that only works for the sample text or a single viewport.
