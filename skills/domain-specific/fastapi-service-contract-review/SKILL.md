---
name: fastapi-service-contract-review
description: Use when designing, reviewing, or debugging FastAPI services, path operations, dependencies, Pydantic models, OpenAPI contracts, validation, auth, middleware, or async runtime behavior.
---

# FastAPI Service Contract Review

Review FastAPI changes from API contract to runtime behavior:

1. Identify affected path operations, request/response models, dependencies, middleware, and authentication boundaries.
2. Check Pydantic validation, status codes, error shapes, headers, background tasks, streaming, and OpenAPI output.
3. Verify async/sync boundaries, database session lifetime, dependency overrides, startup/shutdown hooks, and test clients.
4. Look for contract-breaking schema drift, hidden 500s, blocking calls inside async routes, leaked internals, and unsafe defaults.
5. Validate with focused unit tests, generated OpenAPI inspection, and `curl` or test-client requests when available.
6. Report compatibility impact for existing clients and any behavior not covered by automated tests.

Do not treat a route function as correct until validation, dependency resolution, and response serialization are checked.
