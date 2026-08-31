---
name: appwrite-backend-service-development
description: Use when designing, implementing, or reviewing Appwrite authentication, databases, storage, functions, and permission-aware backend services.
---

# Appwrite Backend Service Development

1. Model users, teams, roles, documents, files, functions, and trust boundaries before choosing Appwrite services or SDK calls.
2. Define collection schemas, indexes, validation, and least-privilege permissions explicitly; test both allowed and denied access for every sensitive resource.
3. Keep API keys, project IDs, endpoint configuration, and function secrets outside source and client bundles; separate development, staging, and production projects.
4. Treat functions and webhooks as versioned services with input validation, idempotency, timeouts, retries, observability, and safe error responses.
5. Verify migrations, backups, rate limits, data residency, and rollback with representative fixtures before release; document client-specific authentication flows.

Do not infer data authorization from a successful request made with an administrator key.
