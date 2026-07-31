---
name: shadcn-ui-component-workflow
description: Use when building, reviewing, or adapting shadcn/ui components, registries, Tailwind tokens, Radix primitives, accessibility states, or copy-paste component ownership.
---

# shadcn/ui Component Workflow

Treat shadcn/ui components as owned source, not opaque dependencies:

1. Identify the component source, registry item, Tailwind tokens, Radix primitive, and local design-system conventions.
2. Copy or adapt the smallest component surface needed for the product workflow.
3. Preserve accessibility semantics, focus behavior, keyboard interactions, ARIA relationships, and reduced-motion handling.
4. Keep variants explicit and type-safe; avoid global style changes for one component.
5. Check dark mode, responsive sizing, long labels, disabled/loading/error states, and form integration.
6. Run lint, type checks, Storybook, visual regression, or browser verification when available.
7. Document local deviations from upstream so future updates are deliberate.

Do not paste a component without reconciling it with the project's tokens, dependencies, and accessibility contract.
