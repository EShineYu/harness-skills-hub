---
name: temporal-workflow-durability-review
description: Use when designing or reviewing Temporal workflows, activities, signals, queries, retries, timeouts, determinism, versioning, or durable execution recovery.
---

# Temporal Workflow Durability Review

Review Temporal code for replay-safe durable execution:

1. Identify workflows, activities, task queues, signals, queries, child workflows, timers, retries, and external side effects.
2. Keep workflow code deterministic; move I/O, randomness, wall-clock reads, and network calls into activities or approved APIs.
3. Review activity idempotency, timeout policy, retry policy, cancellation handling, and compensation behavior.
4. Check versioning, patch markers, workflow evolution, payload compatibility, and long-running migration strategy.
5. Validate signal/query names, payload schemas, authorization boundaries, and backpressure behavior.
6. Use workflow history, replay tests, unit tests, integration tests, or local Temporal runs to prove recovery behavior.
7. Document operational ownership: task queue workers, deployment order, observability, runbooks, and dead-letter handling.

Do not approve a workflow change that works only on a fresh run but fails replay or recovery.
