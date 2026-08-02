---
name: redis-cache-data-model-review
description: Use when designing, debugging, or reviewing Redis caching, key design, TTL policy, Lua scripts, streams, pub/sub, queues, rate limits, locks, or persistence assumptions.
---

# Redis Cache Data Model Review

Use this workflow for Redis changes:

1. Identify the Redis version, client library, deployment mode, persistence settings, eviction policy, and observed workload.
2. Map key names, data structures, TTLs, cardinality, ownership, serialization, and invalidation paths before changing behavior.
3. Separate cache, queue, stream, lock, rate-limit, session, and primary-data responsibilities.
4. Prefer explicit key schemas, bounded cardinality, idempotent operations, and measurable expiry policy over ad hoc keys.
5. Check race conditions, atomicity, Lua scripts, transactions, cluster slot behavior, memory growth, and failure fallback.
6. Verify with focused tests or local Redis commands for the changed key path, then run integration tests when persistence or concurrency changed.
7. Report key schema changes, TTL and eviction assumptions, data-loss risk, and operational metrics to watch.

Do not use Redis as durable primary storage unless the project explicitly accepts that operating model.
