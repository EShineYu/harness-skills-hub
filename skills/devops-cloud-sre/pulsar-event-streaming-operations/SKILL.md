---
name: pulsar-event-streaming-operations
description: Use when designing, reviewing, operating, or troubleshooting Apache Pulsar topics, subscriptions, schemas, tenants, namespaces, clusters, and delivery behavior.
---

# Pulsar Event Streaming Operations

1. Establish tenants, namespaces, topic partitions, producers, subscriptions, consumers, retention, backlog policy, ordering, and delivery requirements.
2. Make subscription type, acknowledgment, retry, dead-letter, schema-compatibility, replication, and compaction choices explicit before changing topic or client configuration.
3. Review authentication, authorization, TLS, namespace isolation, quotas, broker and bookie capacity, and cross-cluster replication with least-privilege access boundaries.
4. Validate a representative produce, consume, reconnect, redelivery, schema-evolution, and backlog scenario; inspect topic stats and operational telemetry.
5. Roll out namespace or retention changes progressively, protect consumer state, and report affected topics, recovery steps, and any untested failure behavior.
