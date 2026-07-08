---
name: storybook-component-workflow
description: Use when building, reviewing, or testing UI components with Storybook-style stories, controls, variants, design states, accessibility checks, visual regression, or design-system documentation.
---

# Storybook Component Workflow

Use stories as a component contract:

1. Identify the component API, required states, variants, and design-system constraints.
2. Add stories for default, edge, loading, empty, error, disabled, interactive, and responsive states.
3. Prefer realistic props and accessible labels over decorative fixtures.
4. Wire controls only for meaningful variant exploration.
5. Check keyboard behavior, focus states, color contrast, and reduced-motion behavior where relevant.
6. Run Storybook build, test runner, accessibility checks, or visual regression when available.
7. Keep story docs focused on usage boundaries and design decisions.

Do not use one happy-path story as proof that a component is design-ready.
