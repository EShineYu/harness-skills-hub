---
name: ray-distributed-computing
description: Use when designing, reviewing, or debugging Ray tasks, actors, data pipelines, resource scheduling, retries, object-store behavior, or distributed Python execution.
---

# Ray Distributed Computing

Review Ray workloads around explicit distributed contracts:

1. Identify the driver, tasks, actors, object references, data boundaries, and expected execution topology.
2. Check CPU/GPU/custom-resource declarations, placement, concurrency, backpressure, and scheduling fairness.
3. Separate pure retryable tasks from stateful actors; make idempotency, cancellation, and failure recovery explicit.
4. Trace serialization, object-store ownership, spilling, data locality, and cross-worker movement for memory risks.
5. Validate scaling, checkpointing, observability, and dependency/runtime reproducibility across workers.
6. Exercise a deterministic local fixture and a representative multi-worker path, including failures and retries.

Do not treat a successful local task as proof that resource placement, retries, or distributed data movement are correct.
