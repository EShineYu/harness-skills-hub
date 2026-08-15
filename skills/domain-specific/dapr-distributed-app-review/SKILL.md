---
name: dapr-distributed-app-review
description: Use when designing, reviewing, debugging, or operating Dapr-based distributed applications, including sidecars, state stores, pub/sub, actors, service invocation, secret stores, and resiliency.
---

# Dapr Distributed Application Review

Use this workflow for Dapr work:

1. Identify the Dapr version, sidecar injection, placement service, component definitions, scopes, and the host runtime/deployment model before changing application flow.
2. Trace an operation through service invocation, pub/sub, state store, actor runtime, bindings, configuration, secrets, and resiliency policies.
3. Keep component schemas, namespaces, scopes, retry/timeout policies, secret references, and state consistency explicit and auditable.
4. Review credential handling, component access, actor idempotency, outbox/tombstone behavior, and upgrade compatibility.
5. Validate with sidecar logs, Dapr control-plane diagnostics, and targeted integration tests before changing production traffic.
6. Report state loss risks, non-idempotent actors, missing retries, secret exposure, and untested component behaviors separately.

Do not change component scopes, secrets, state stores, or pub/sub topics without explicit authorization.
