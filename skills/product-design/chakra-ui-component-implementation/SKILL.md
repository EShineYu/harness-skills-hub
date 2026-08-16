---
name: chakra-ui-component-implementation
description: Use when designing, reviewing, debugging, or maintaining Chakra UI React interfaces, including composition, theming, responsive behavior, accessibility, and color modes.
---

# Chakra UI Component Implementation

Use this workflow for Chakra UI interface changes:

1. Identify the Chakra UI version, provider and theme ownership, styling approach, color-mode setup, affected routes, and supported viewports.
2. Compose the smallest suitable primitives while preserving semantic HTML, accessible names, keyboard behavior, focus order, validation messages, and screen-reader context.
3. Put reusable tokens, recipes, and component variants in the established theme layer; avoid one-off overrides that fight component state or color mode.
4. Check loading, empty, error, disabled, overflow, contrast, and responsive states in the rendered application.
5. Validate server/client boundaries and style hydration when the app uses SSR or streaming.

Do not replace accessible component behavior or introduce a parallel design system without an explicit product decision.
