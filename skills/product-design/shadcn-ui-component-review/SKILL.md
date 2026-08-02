---
name: shadcn-ui-component-review
description: Use when reviewing or building shadcn/ui components, Tailwind styling, accessibility, composition, design tokens, forms, and local component ownership.
---

# shadcn/ui Component Review

Use this workflow for shadcn/ui component work:

1. Identify the framework, registry source, component ownership model, Tailwind setup, theme tokens, and accessibility requirements.
2. Treat generated components as local source code that must match the project's design system and conventions.
3. Review composition, variants, keyboard behavior, focus states, labels, forms, validation, and responsive layout.
4. Keep changes scoped to the component and shared primitives that genuinely own the behavior.
5. Avoid decorative wrappers or one-off style forks when a token, variant, or existing primitive is the right boundary.
6. Verify with typecheck, lint, visual inspection, and interaction checks for keyboard and screen-reader semantics where possible.
7. Report unresolved token decisions, accessibility gaps, and component API tradeoffs.

Do not paste registry code without adapting it to the project's existing UI architecture.
