---
name: gin-go-api-development
description: Use when designing, refactoring, or reviewing Gin HTTP services, routers, middleware, request binding, validation, error handling, dependencies, or tests.
---

# Gin Go API Development

Use this workflow for Gin services:

1. Identify the Gin version, router construction, route groups, middleware order, configuration source, dependency lifecycle, and test commands.
2. Trace requests through middleware, binding, validation, handlers, domain services, persistence clients, error mapping, and response serialization.
3. Keep route groups, authentication, authorization, CORS, rate limits, recovery, and logging policies explicit and scoped to the required endpoints.
4. Validate request payloads and map domain errors to stable HTTP contracts without leaking internal error details.
5. Manage context cancellation, timeouts, startup or shutdown lifecycle, and external-client dependencies deliberately.
6. Test affected handlers with `httptest` and focused integration tests, including invalid input, authorization, and error-response paths.
7. Report changed API contracts, middleware-order assumptions, configuration requirements, and unverified external effects.

Do not use `gin.Context` as a hidden dependency carrier across layers when a typed dependency boundary is available.
