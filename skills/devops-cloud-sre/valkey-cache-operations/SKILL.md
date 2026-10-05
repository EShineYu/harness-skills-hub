---
name: valkey-cache-operations
description: Use when designing, configuring, operating, or reviewing Valkey caches, replication, persistence, and client behavior.
---

# Valkey Cache Operations

Operate Valkey with explicit data, failure, and recovery contracts:

1. Define key namespaces, value formats, ownership, TTLs, invalidation rules, hot-key limits, and whether each datum is a cache, queue, lock, or source of truth.
2. Select standalone, replication, Sentinel, or cluster topology from availability, consistency, throughput, and failure-domain requirements.
3. Review eviction, persistence, replication lag, resharding, failover, client timeouts, connection pools, and backpressure under realistic load.
4. Enforce ACLs, TLS, network isolation, secret rotation, safe command policies, and tenant boundaries; never expose an unauthenticated server.
5. Test cache-miss storms, stale reads, duplicate writes, lock expiry, failover, restore, resharding, and capacity exhaustion with observable runbooks.
6. Monitor latency, hit ratio, memory fragmentation, evictions, rejected connections, replication health, and command cost; document rollback and data-loss limits.

Do not assume a green ping or high hit ratio proves correctness, durability, or safe failover.
