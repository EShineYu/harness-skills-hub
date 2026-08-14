---
name: swagger-ui-api-documentation
description: Use when configuring, reviewing, debugging, or publishing Swagger UI API documentation, including OpenAPI loading, deployment, authentication, request interception, CORS, theming, and documentation usability.
---

# Swagger UI API Documentation

Use this workflow for Swagger UI work:

1. Identify the Swagger UI version, deployment path, OpenAPI source URL or embedded specification, hosting environment, authentication scheme, and intended audience.
2. Separate specification correctness from UI integration: verify the document first, then configuration, asset delivery, CORS, server URLs, request interception, and browser behavior.
3. Ensure the published UI does not expose privileged credentials, internal servers, misleading examples, or write operations that a reader cannot safely understand.
4. Review OAuth, authorization persistence, redirect URLs, content-security policy, proxy behavior, base paths, and static asset cache rules as deployment concerns.
5. Test the rendered documentation with representative operations, authentication states, validation errors, and production-like URLs in a real browser when available.
6. Report API contract defects, browser-only integration failures, insecure authorization defaults, stale specifications, and unverified deployment assumptions separately.

Do not enable credential persistence, inject secrets, or expose production write endpoints without explicit authorization.
