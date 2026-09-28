---
name: sveltekit-full-stack-development
description: Use when designing, implementing, reviewing, or debugging SvelteKit applications, routing, load functions, form actions, SSR, adapters, or browser/server boundaries.
---

# SvelteKit Full-Stack Development

Use a route- and boundary-aware workflow for SvelteKit:

1. Map routes, layouts, server load functions, form actions, hooks, API endpoints, adapters, and deployment targets.
2. Keep browser/server boundaries explicit; review data serialization, cookies, sessions, CSRF, environment variables, and private module imports.
3. Check SSR, hydration, invalidation, streaming, error/fallback paths, redirects, and cache behavior for consistency across navigation modes.
4. Review form validation, progressive enhancement, accessibility, state ownership, and client-only integrations.
5. Verify with the narrowest type, lint, unit, component, end-to-end, build, and adapter-specific checks available.
6. Report framework-version assumptions, runtime differences, security-sensitive data flows, and remaining browser coverage.

Prefer server-owned authority and typed load/action contracts over duplicating state in the browser.
