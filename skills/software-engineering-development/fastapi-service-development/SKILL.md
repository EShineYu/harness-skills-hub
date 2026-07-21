---
name: fastapi-service-development
description: Use when designing, implementing, reviewing, or debugging FastAPI services, routers, dependencies, Pydantic models, OpenAPI schemas, async handlers, middleware, background tasks, or production API behavior.
---

# FastAPI Service Development

Build FastAPI services around explicit contracts:

1. Identify the route, request model, response model, dependency graph, auth boundary, and error behavior.
2. Keep validation in Pydantic models or dependencies instead of hidden handler branches.
3. Check async boundaries, blocking I/O, transaction scope, background tasks, and lifespan hooks.
4. Verify OpenAPI output, status codes, headers, and exception handlers match the API contract.
5. Test with `TestClient`, async client tests, or real HTTP calls depending on the risk.
6. Report the exact route behavior changed, compatibility risk, and verification command.

Do not treat a handler that returns the happy path as a production-ready API.
