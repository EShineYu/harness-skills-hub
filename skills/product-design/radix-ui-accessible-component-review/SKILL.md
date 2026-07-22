---
name: radix-ui-accessible-component-review
description: Use when reviewing Radix UI component composition, accessibility semantics, keyboard interactions, focus management, portals, controlled state, and styling integration.
---

# Radix UI Accessible Component Review

Use this workflow for Radix UI component work:

1. Identify the primitive, composition pattern, controlled or uncontrolled state, styling system, portal target, and accessibility requirements.
2. Separate visual styling issues, semantic markup, keyboard behavior, focus management, collision handling, and server/client rendering concerns.
3. Preserve Radix-provided roles, attributes, focus guards, and event handlers unless the replacement behavior is proven equivalent.
4. Check labels, descriptions, disabled states, escape handling, outside clicks, nested overlays, and screen-reader-visible names.
5. Keep design-system wrappers thin and predictable; avoid hiding required primitive props behind inflexible abstractions.
6. Verify with component tests, Storybook interaction tests, accessibility checks, or real browser keyboard navigation.
7. Report unsupported composition, focus traps, SSR hydration risks, and any accessibility behavior not manually verified.

Do not trade away keyboard or assistive-technology behavior for visual convenience.
