---
name: etcd-distributed-key-value-operations
description: Use when designing, reviewing, debugging, or operating etcd clusters, leases, watches, compaction, authentication, backup, and restore.
---

# etcd Distributed Key-Value Operations

1. Define key ownership, consistency requirements, lease lifetimes, watch consumers, quorum, member topology, and failure domains before changing data or cluster settings.
2. Keep client and peer traffic authenticated with scoped roles, certificate rotation, network restrictions, and separate maintenance credentials.
3. Make request deadlines, retries, idempotency, revision handling, compaction, defragmentation, and alarm behavior explicit for every client workflow.
4. Diagnose incidents from endpoint health, leader changes, raft indexes, request latency, disk durability, and watch progress without mutating state blindly.
5. Test snapshots, restore procedures, member replacement, quorum loss, and upgrade compatibility in an isolated cluster before production changes.

Do not delete keys to reduce database size, restore an unverified snapshot over a live quorum, or assume a successful write means every watcher has observed it.
