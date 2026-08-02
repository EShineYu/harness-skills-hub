---
name: express-api-middleware-review
description: Use when reviewing or repairing Express API routing, middleware order, error handling, validation, security headers, async handlers, and production service behavior.
---

# Express API Middleware Review

Use this workflow for Express API and middleware work:

1. Identify the route entry points, middleware stack order, body parsing, validation, authentication, and error boundary.
2. Separate routing bugs, async error propagation, request parsing, response contracts, security headers, and observability.
3. Review middleware ordering before changing route handlers; ordering often explains behavior more than handler code.
4. Check input validation, output shape, status codes, CORS, cookies, sessions, proxies, rate limits, and static assets.
5. Prefer centralized error handling and narrow route fixes over duplicated try/catch blocks in every handler.
6. Verify with real HTTP requests or focused integration tests that cover success, validation failure, and error paths.
7. Report untested middleware branches, production proxy assumptions, and any changed public API behavior.

Do not silently change status codes, response bodies, or authentication behavior without updating consumers or docs.
