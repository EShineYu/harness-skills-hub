---
name: cockroachdb-distributed-sql-design
description: Use when designing, reviewing, debugging, or operating CockroachDB schemas, transactions, multi-region layouts, migrations, backups, and failover.
---

# CockroachDB Distributed SQL Design

1. Model entities, access patterns, transaction boundaries, contention hotspots, locality, survival goals, and consistency requirements before choosing keys or regions.
2. Use least-privilege SQL roles, encrypted connections, protected backups, and explicit handling for PII and cross-region data residency.
3. Make serializable retry loops, idempotency, schema-change compatibility, indexes, leases, timeouts, and online migration sequencing explicit.
4. Diagnose incidents with retry errors, contention, range health, replication latency, locality, query plans, and historical workload evidence.
5. Validate migrations, failover, backup/restore, region loss, and rolling upgrades against representative traffic before production rollout.

Do not assume a transaction will never retry, use sequential keys without hotspot analysis, or remove a region or index before checking locality and recovery impact.
