---
name: hono-web-api-development
description: Use when designing, reviewing, or repairing Hono applications, routes, middleware, validation, runtime adapters, error handling, and API deployments.
---

# Hono Web API Development

Use this workflow for Hono service work:

1. Identify the runtime adapter, deployment platform, route base path, middleware order, bindings, and public API contract before changing handlers.
2. Validate parameters, query strings, headers, and bodies at the boundary; map validated data into domain operations rather than letting transport shapes leak across layers.
3. Apply authentication, authorization, tenancy, CORS, rate limiting, and request-size controls at the correct middleware or route boundary.
4. Return consistent error shapes without exposing stack traces, upstream credentials, or implementation details. Preserve meaningful status codes and correlation context.
5. Keep runtime-specific bindings and secrets outside source control and make local, test, and deployed configuration explicit.
6. Test the deployed adapter's request path as well as unit behavior, including malformed input, auth failures, method mismatches, and error middleware.

Do not treat edge-runtime compatibility as assumed: verify the target adapter and deployed behavior explicitly.
