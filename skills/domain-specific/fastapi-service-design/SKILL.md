---
name: fastapi-service-design
description: Use when building or reviewing FastAPI services, routers, dependency injection, Pydantic models, async behavior, validation, and OpenAPI output.
---

# FastAPI Service Design

Follow this workflow for FastAPI work:

1. Read routers, dependencies, Pydantic models, middleware, startup/shutdown hooks, and database/session ownership.
2. Keep request validation at the API boundary and business rules in service code.
3. Check async code for blocking calls, leaked sessions, missing awaits, and unsafe background tasks.
4. Verify auth, error responses, status codes, response models, and generated OpenAPI output.
5. Add focused tests through the real ASGI app or test client for route behavior.
6. Prefer small router/service changes over framework-wide rewrites.

Do not hide validation or dependency failures behind generic 500 responses.
