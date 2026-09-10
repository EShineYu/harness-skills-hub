---
name: osquery-endpoint-observability
description: Use when designing, reviewing, operating, or troubleshooting osquery endpoint telemetry, packs, scheduled queries, fleet configuration, log pipelines, and response workflows.
---

# osquery Endpoint Observability

Use this workflow for osquery operations:

1. Establish fleet ownership, enrolled platforms, osquery version, config and logger plugins, update path, data retention, and incident-response consumers.
2. Define queries around a concrete detection or inventory question; document expected platforms, table availability, frequency, differential behavior, and false-positive risk.
3. Review packs, schedules, discovery queries, distributed queries, and decorators for endpoint cost, privilege requirements, sensitive fields, and failure modes.
4. Protect enrollment secrets, transport credentials, query results, and log destinations; restrict who can issue live or distributed queries and retain audit evidence.
5. Validate representative endpoints, query latency, result volume, log delivery, disabled-query behavior, and downstream detections before fleet rollout.

Do not deploy expensive or highly privileged queries fleet-wide without performance evidence, access controls, and a rollback path.
