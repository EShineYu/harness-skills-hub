---
name: consul-service-discovery-operations
description: Use when designing, configuring, troubleshooting, or reviewing HashiCorp Consul service discovery, health checks, KV, ACLs, and multi-datacenter operations.
---

# Consul Service Discovery Operations

Operate Consul with explicit service and failure boundaries:

1. Map agents, servers, datacenters, namespaces, partitions, service registrations, health checks, DNS/HTTP clients, and the desired failure behavior.
2. Make registrations, tags, metadata, checks, deregistration, TTLs, and maintenance mode idempotent; keep application ownership separate from catalog state.
3. Review ACL policies, tokens, gossip encryption, TLS, certificate rotation, and admin/API exposure before enabling discovery or KV access.
4. Validate consistency and availability expectations for catalog, KV, prepared queries, service mesh, and cross-datacenter federation; document stale or blocking reads where relevant.
5. Test startup, rolling replacement, unhealthy instances, partitions, leader changes, expired checks, DNS caching, and recovery with real health and query evidence.
6. Keep runbooks for backup/restore, quorum and raft health, upgrades, config changes, observability, and safe rollback; never log tokens or private certificates.

Do not use Consul KV as an unbounded database or broaden ACLs to make a failing registration appear healthy.
