---
name: pyroscope-continuous-profiling
description: Use when instrumenting, querying, or investigating Grafana Pyroscope continuous profiles for CPU, memory, goroutine, mutex, wall-time, and service performance regressions.
---

# Pyroscope Continuous Profiling

1. Define the service, runtime, deployment, profile type, time range, release marker, and user-impact hypothesis before querying data.
2. Check agent/instrumentation version, sampling rate, labels, cardinality, retention, access controls, and overhead before enabling collection.
3. Compare a known-good and suspect window; correlate profiles with traces, logs, metrics, deploys, traffic, and resource limits rather than reading a flame graph in isolation.
4. Validate symbolization, aggregation, exemplars, missing data, clock/time-zone assumptions, and representative load before naming a hot path.
5. Report query scope, profile evidence, top frames, confidence, remediation, re-measurement plan, and any sampling or coverage limitation.

Do not expose request payloads or secrets through labels, and do not infer causality from a single sampled profile.
