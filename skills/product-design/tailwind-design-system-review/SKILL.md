---
name: tailwind-design-system-review
description: Use when reviewing, implementing, or debugging Tailwind CSS design systems, utility classes, responsive layouts, tokens, dark mode, variants, or component styling consistency.
---

# Tailwind Design System Review

Keep utility-first styling consistent with the product system:

1. Identify the Tailwind version, config, content globs, theme tokens, plugins, and component library boundaries.
2. Prefer existing tokens, variants, and component patterns over one-off arbitrary values.
3. Check responsive behavior, overflow, text wrapping, interaction states, dark mode, and accessibility contrast.
4. Keep layout primitives stable so content changes do not cause unexpected shifts.
5. Verify in a real browser or screenshot for user-facing UI changes.
6. Report changed visual behavior, affected breakpoints, and any token or config changes.

Do not solve local styling drift by adding another unrelated visual pattern.
