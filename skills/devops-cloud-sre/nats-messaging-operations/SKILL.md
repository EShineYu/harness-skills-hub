---
name: nats-messaging-operations
description: Use when designing, reviewing, operating, or troubleshooting NATS Core and JetStream messaging, subjects, consumers, security, clustering, and delivery behavior.
---

# NATS Messaging Operations

Use this workflow for NATS systems:

1. Determine whether each flow uses Core NATS or JetStream, then document subject taxonomy, publishers, subscribers, queue groups, retention, ordering, delivery guarantees, and tenant boundaries.
2. For JetStream, make stream and consumer configuration explicit: storage, replicas, retention, durable names, acknowledgment policy, pull or push mode, redelivery, replay, and duplicate handling.
3. Review account, user, JWT or credential, subject-permission, TLS, leaf-node, gateway, and cluster settings together; verify least privilege across every publish and subscribe path.
4. Validate a representative publish, request-reply, consumer acknowledgment, reconnect, and failure scenario; inspect server health, consumer lag, redelivery, storage, and authorization telemetry.
5. Roll out topology or retention changes progressively, protect existing streams and consumer state, and report affected subjects, delivery semantics, recovery procedure, and remaining operational assumptions.

Do not use broad subject wildcards across tenant boundaries, assume Core NATS provides durable delivery, or delete streams and consumers before verifying retention, replay, and recovery consequences.
