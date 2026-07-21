---
name: tailwindcss-ui-styling
description: Use when building, reviewing, or debugging Tailwind CSS styling, design tokens, responsive layouts, dark mode, variants, component classes, utility conflicts, or Tailwind configuration.
---

# Tailwind CSS UI Styling

Use Tailwind utilities as a design-system implementation surface:

1. Identify the component intent, existing design tokens, breakpoints, color mode, and Tailwind version or config.
2. Prefer existing tokens and component patterns before adding custom utilities or arbitrary values.
3. Check responsive behavior, state variants, focus styles, reduced motion, contrast, spacing rhythm, and text overflow.
4. Look for utility conflicts, class-order confusion, duplicated variants, purge/content issues, and runtime-generated class names.
5. Validate with the project's build, browser viewports, Storybook, or visual checks when available.
6. Report what was visually verified and what still depends on design review.

Do not treat a dense class string as correct until the rendered states are inspected.
