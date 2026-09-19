---
name: kestra-workflow-orchestration
description: Use when designing, reviewing, debugging, or operating Kestra event-driven workflows, triggers, tasks, schedules, retries, workers, and deployments.
---

# Kestra Workflow Orchestration

1. Model the event, inputs, task graph, concurrency, state, data retention, and delivery guarantees before editing a flow.
2. Keep secrets in Kestra's secret manager or an approved external provider; scope permissions and worker access to the smallest required resources.
3. Make retries, timeouts, idempotency keys, backpressure, failure handlers, and dead-letter behavior explicit for every side-effecting task.
4. Reproduce failures with the same plugin versions, runner resources, input payload, schedule, and external dependencies; inspect execution state and logs.
5. Validate flows in a non-production namespace, observe metrics and queue depth, then promote with versioned definitions and a tested replay or rollback path.

Do not make non-idempotent tasks silently retry, embed credentials in flow definitions, or delete execution history before confirming audit and recovery requirements.
