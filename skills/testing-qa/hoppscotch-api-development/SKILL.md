---
name: hoppscotch-api-development
description: Use when designing, exploring, debugging, or verifying HTTP, GraphQL, WebSocket, or REST API workflows with Hoppscotch collections and environments.
---

# Hoppscotch API Development

1. Identify the API contract, authentication mode, environment variables, request dependencies, and expected response assertions before editing a collection.
2. Keep secrets in environment scopes, separate local/staging/production values, and never commit exported tokens or cookies.
3. Make request ordering, pre-request scripts, post-response tests, headers, timeouts, and retry behavior explicit; avoid hidden state between requests.
4. Reproduce failures with the same collection, environment, network path, and content type, then compare status, headers, payload, and timing.
5. Export a minimal reproducible collection, run the relevant assertions in CI or a controlled environment, and document ownership and rollback for contract changes.

Do not use production credentials in shared collections or treat a successful status code as proof that the response schema and side effects are correct.
