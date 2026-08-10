---
name: trpc-end-to-end-api-design
description: Use when designing, implementing, reviewing, or debugging tRPC routers, procedures, input validation, context, authorization, client integration, errors, or end-to-end TypeScript contracts.
---

# tRPC End-to-End API Design

Build tRPC changes around a stable client-server contract:

1. Identify the router boundary, caller, transport or framework adapter, client integration, input and output schemas, and compatibility requirements.
2. Put authentication, authorization, tenancy, and request-scoped dependencies in explicit context and middleware; verify every protected procedure uses them.
3. Validate external input at the procedure boundary and expose deliberate output shapes instead of leaking persistence or internal error objects.
4. Check query and mutation cache keys, invalidation, optimistic updates, serialization, batching, subscriptions, retries, and error mapping.
5. Exercise authorized, unauthorized, malformed, empty, and failure cases through the real caller path; report client and server version risks.

Do not equate TypeScript inference with runtime validation, authorization, or a backward-compatible API contract.
