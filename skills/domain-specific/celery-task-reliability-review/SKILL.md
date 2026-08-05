---
name: celery-task-reliability-review
description: Use when reviewing or debugging Celery task workflows, including retries, acknowledgements, idempotency, routing, transactions, result backends, and scheduling.
---

# Celery Task Reliability Review

Use this workflow for Celery changes:

1. Map producers, broker, workers, result backend, beat scheduler, queues, routing keys, visibility or acknowledgement behavior, and transaction boundaries.
2. Make task inputs serializable and task effects idempotent; check duplicate delivery, late acknowledgement, time limits, and retry backoff.
3. Review worker concurrency, prefetch, rate limits, task priorities, failure handling, dead-letter or recovery paths, and result retention.
4. Ensure database commits, external calls, and task publication cannot create silent lost work or inconsistent state.
5. Exercise success, retry, timeout, crash, duplicate, and recovery paths with focused tests and report broker or deployment assumptions.
