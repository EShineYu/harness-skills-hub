---
name: ant-design-component-system
description: Use when implementing, reviewing, or troubleshooting Ant Design React components, themes, tokens, forms, tables, accessibility, and version migrations.
---

# Ant Design Component System

Use this workflow for Ant Design changes:

1. Identify the Ant Design version, component composition, design tokens, locale, CSS strategy, form state, data-loading path, and responsive or accessibility requirements.
2. Prefer documented component APIs and token overrides; keep validation, keyboard behavior, focus management, and semantic structure explicit.
3. Trace controlled values, table pagination/sorting, async feedback, theme inheritance, and SSR or bundler boundaries before changing implementation.
4. Verify representative interaction states and responsive layouts with component tests or a real browser flow, and report version, browser, and visual-regression risks not covered.
