---
name: tailwind-ui-implementation
description: Use when implementing, reviewing, or refactoring Tailwind CSS interfaces, responsive layouts, design tokens, utility classes, or component styling.
---

# Tailwind UI Implementation

Use Tailwind as a design-system implementation tool, not as an excuse for ad hoc styling:

1. Identify the component state, responsive breakpoints, layout constraints, theme tokens, dark mode behavior, and accessibility requirements.
2. Prefer existing project tokens, class patterns, variants, and component abstractions before adding new utility combinations.
3. Check spacing, typography, focus states, contrast, overflow, wrapping, hit targets, and loading/empty/error states across viewports.
4. Reduce repeated class clusters only when the project already has a component or variant pattern for that abstraction.
5. Validate with the project's build/lint path and browser screenshots or visual inspection for the affected states.
6. Report any browser, container size, or content-length assumption that still needs design review.

Do not treat a visually acceptable desktop screenshot as proof that the responsive interface is complete.
