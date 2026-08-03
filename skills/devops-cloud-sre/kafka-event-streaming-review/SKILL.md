---
name: kafka-event-streaming-review
description: Use when designing, reviewing, or debugging Apache Kafka producers, consumers, topics, partitions, consumer groups, retries, ordering, transactions, schemas, retention, or operations.
---

# Kafka Event Streaming Review

Use this workflow for Kafka changes:

1. Map producers, topics, partitions, consumer groups, schemas, retention, and the expected delivery and ordering guarantees.
2. Trace offsets, acknowledgements, rebalances, retries, dead-letter handling, idempotency, and transaction boundaries through the full event path.
3. Check key selection, partition growth, consumer lag, serialization compatibility, backpressure, security, and operational failure recovery.
4. Prefer explicit guarantees and observable failure handling over assumptions about exactly-once behavior.
5. Verify with focused producer/consumer tests and a representative broker setup when possible; report any untested load or failover risk.
