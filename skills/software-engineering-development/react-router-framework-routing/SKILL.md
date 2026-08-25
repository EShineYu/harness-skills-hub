---
name: react-router-framework-routing
description: Use when designing, reviewing, or repairing React Router routes, nested layouts, loaders, actions, fetchers, navigation state, redirects, and route-error behavior.
---

# React Router Framework Routing

Use this workflow for React Router application work:

1. Identify the router mode, runtime, route tree, URL contract, rendering boundary, and deployed base path before changing a route.
2. Review nested routes, dynamic parameters, search parameters, links, redirects, loaders, actions, fetchers, pending UI, and error boundaries as one navigation flow.
3. Validate authorization, tenancy, and business invariants on the server-side action or loader boundary; client route guards are not sufficient protection.
4. Keep mutations explicit and idempotent where retries or browser resubmission are possible. Do not expose sensitive loader data to a route that does not need it.
5. Test direct URL entry, back and forward navigation, cancelled navigation, loading and error states, invalid parameters, and action failures.
6. Preserve existing URLs, deep links, and response contracts unless a migration and redirect strategy is explicit.

Do not turn route reorganization into an unplanned navigation or authorization redesign.
