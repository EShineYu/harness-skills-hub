---
name: n8n-workflow-automation
description: Use when designing, reviewing, debugging, or documenting n8n-style automation workflows, triggers, nodes, credentials, retries, webhooks, schedules, branching, idempotency, and operational handoff.
---

# n8n Workflow Automation

Design automations as durable workflows:

1. Define the trigger, inputs, owners, success condition, and failure notification path.
2. Map each node's data contract, credentials, side effects, and rate limits.
3. Add idempotency keys, deduplication, pagination, retries, and timeout handling where needed.
4. Keep secrets in credentials or environment configuration, never inline workflow data.
5. Test with representative payloads, empty results, partial failures, and repeated runs.
6. Document activation, rollback, monitoring, and manual replay steps.
7. Separate exploratory workflow drafts from production automation.

Do not ship a workflow that only works for the first sample payload.
