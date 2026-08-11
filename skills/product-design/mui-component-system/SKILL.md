---
name: mui-component-system
description: Use when designing, reviewing, debugging, or maintaining Material UI React interfaces, including component composition, theming, tokens, responsive behavior, accessibility, state, styling, and SSR integration.
---

# MUI Component System

Use this workflow for MUI interface changes:

1. Identify the MUI package and version, React rendering mode, theme ownership, styling engine, design tokens, affected routes, and supported viewport range.
2. Compose the smallest suitable MUI primitives and preserve semantic HTML, keyboard behavior, focus order, labels, validation messages, and screen-reader context.
3. Centralize reusable visual decisions in the theme or established component variants; avoid one-off selector overrides that fight state classes or break upgrades.
4. Check responsive layout, loading, empty, error, disabled, and overflow states, then verify color contrast and interaction behavior in the rendered application.
5. For SSR or streaming applications, validate style injection, hydration, color-scheme behavior, and client-only component boundaries.

Do not replace accessible defaults or introduce visual conventions that conflict with the repository's existing design system.
