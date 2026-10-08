---
name: microsoft-agent-framework-orchestration
description: Use when designing, implementing, testing, or reviewing Python or .NET agents and multi-agent workflows with Microsoft Agent Framework.
---

# Microsoft Agent Framework Orchestration

1. Define each agent's responsibility, input/output contract, state ownership, handoff rule, and terminal success or failure condition before implementation.
2. Give tools least privilege; validate untrusted arguments, isolate side effects, and require an explicit approval boundary for production mutations.
3. Make cancellation, timeouts, retries, idempotency, and duplicate-event behavior explicit at every orchestration boundary.
4. Keep provider credentials and tenant data out of prompts, logs, and traces; redact sensitive payloads while retaining useful correlation IDs.
5. Test one-agent, failed-tool, malformed-output, interrupted-handoff, and repeated-run paths with deterministic doubles before live-provider checks.
6. Record deployment compatibility, observability signals, escalation paths, and rollback behavior for each workflow.

Do not treat a multi-agent demo as proof of reliable orchestration.
