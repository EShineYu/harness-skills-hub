---
name: vue-frontend-development
description: Use when building, reviewing, or debugging Vue 3 applications, Composition API code, reactivity, components, routing, state, SSR, accessibility, performance, or frontend build behavior.
---

# Vue Frontend Development

Use this workflow for Vue application changes:

1. Identify the Vue version, build tool, router, state library, and rendering mode before changing code.
2. Trace component props, emits, slots, composables, watchers, lifecycle cleanup, and async state across the affected path.
3. Check that reactivity boundaries, list keys, hydration behavior, loading/error states, and accessibility semantics match the intended UI behavior.
4. Prefer the smallest change that preserves the project's existing component and state patterns.
5. Verify with the narrowest relevant unit, component, browser, type, and build checks, then report unverified browser or SSR risk.
