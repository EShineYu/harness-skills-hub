---
name: jaeger-trace-investigation
description: Use when investigating incidents or debugging distributed services with Jaeger traces, trace context, spans, sampling, service dependencies, latency, or errors.
---

# Jaeger Trace Investigation

Use this workflow for trace-backed investigations:

1. Define the incident window, timezone, environment, release, affected endpoint, tenant-safe correlation identifiers, and expected request path.
2. Start from a representative trace, then inspect span timing, parent-child relationships, service and operation names, errors, retries, and downstream dependencies.
3. Check trace-context propagation at every protocol boundary; distinguish missing instrumentation from a genuinely absent downstream call.
4. Compare slow or failed traces against a known-good cohort and correlate evidence with logs, metrics, deployments, and dependency health.
5. Record the trace ID, query filters, sampling limitations, timestamps, supported conclusion, and next action.

Do not treat a missing trace as proof that a request did not occur when sampling or propagation may be incomplete.
