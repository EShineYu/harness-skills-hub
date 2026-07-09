---
name: nextjs-app-router-review
description: Use when building, reviewing, or debugging Next.js App Router routes, layouts, server components, client boundaries, caching, data fetching, metadata, middleware, or deployment behavior.
---

# Next.js App Router Review

Review Next.js changes from route intent to runtime behavior:

1. Identify the affected route segment, layout hierarchy, rendering mode, and deployment target.
2. Check server/client component boundaries, data fetching, cache settings, revalidation, dynamic params, metadata, and middleware.
3. Verify route handlers, server actions, redirects, cookies, headers, and error/loading boundaries.
4. Look for hydration hazards, accidental client bundles, stale cache behavior, secret exposure, and runtime mismatch between Node.js and Edge.
5. Validate with the project test/build command, route-level smoke checks, or browser verification when available.
6. Report the exact behavior verified and any runtime assumptions that still need production confirmation.

Do not treat a passing TypeScript check as proof that routing, caching, and hydration behavior are correct.
