---
name: activepieces-workflow-automation
description: Use when designing, reviewing, debugging, or handing off Activepieces automations, AI agents, pieces, triggers, and MCP-connected workflows.
---

# Activepieces Workflow Automation

1. Define the trigger, input contract, owner, success condition, retry behavior, and failure-notification path before building a flow.
2. Review each piece for credential scope, input validation, rate limits, pagination, and downstream side effects; never embed secrets in flow data.
3. Add stable idempotency or deduplication controls before creating tickets, sending messages, charging accounts, or mutating third-party records.
4. Keep AI-agent tools narrowly scoped and require confirmation for irreversible or high-impact actions.
5. Test representative, empty, malformed, delayed, partially failed, and replayed payloads before enabling the production trigger.
6. Document activation, versioning, monitoring, manual replay, credential rotation, and rollback ownership.

Do not enable a flow that only succeeds for its first sample payload.
