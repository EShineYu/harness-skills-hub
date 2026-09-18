---
name: aspnet-core-service-development
description: Use when designing, implementing, reviewing, testing, or operating ASP.NET Core web APIs, MVC/Razor apps, middleware, dependency injection, configuration, authentication, and hosting.
---

# ASP.NET Core Service Development

1. Establish the target .NET and ASP.NET Core versions, hosting model, endpoint contract, authentication scheme, data boundaries, and deployment environment before changing behavior.
2. Keep middleware order, dependency-injection lifetimes, options binding, endpoint metadata, validation, serialization, and OpenAPI output consistent with the intended request pipeline.
3. Apply authorization at the resource boundary, validate untrusted input, protect secrets and forwarded headers, and make error responses actionable without exposing internals.
4. Test representative success, validation, authorization, cancellation, timeout, concurrency, and failure paths with the real hosting configuration; inspect logs and health checks.
5. Treat migrations, configuration changes, and hosting changes as deployable contracts; document compatibility, rollback, and observability before promotion.

Do not register disposable services with an incompatible lifetime, trust client-supplied identity or forwarded headers blindly, or enable broad production diagnostics to simplify debugging.
