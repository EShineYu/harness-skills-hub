---
name: nextjs-app-router-review
description: Use when reviewing, migrating, or debugging Next.js App Router projects, route handlers, server components, caching, metadata, or deployment behavior.
---

# Next.js App Router Review

Use this workflow for Next.js App Router work:

1. Identify the Next.js version, router mode, runtime target, deployment platform, and affected route segment before changing code.
2. Separate server components, client components, route handlers, server actions, middleware, and shared modules.
3. Check data fetching, caching, revalidation, dynamic rendering, metadata, redirects, and error boundaries as one routing system.
4. Keep client boundaries narrow; do not move logic into client components unless browser APIs or interactivity require it.
5. Verify behavior with the project's lint, typecheck, build, and the smallest realistic browser or HTTP flow.
6. Report any unverified deployment assumptions, cache invalidation risks, and route-level behavior changes.

Do not treat local rendering success as proof of production cache or runtime behavior.
