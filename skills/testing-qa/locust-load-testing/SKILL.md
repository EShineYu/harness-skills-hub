---
name: locust-load-testing
description: Use when designing, reviewing, or debugging Locust performance and load tests for HTTP or other protocols, including user models, workloads, metrics, and distributed runs.
---

# Locust Load Testing

Use this workflow for Locust changes:

1. Define the workload model, user journeys, target environment, data isolation, arrival rate, duration, and performance objectives before writing tasks.
2. Trace user classes, wait times, task weights, authentication, generated data, client calls, checks, and cleanup for realistic behavior.
3. Keep scenarios deterministic where possible, avoid shared mutable state, and distinguish closed-loop throughput from the target's actual arrival pattern.
4. Start with a small smoke load, then ramp to the intended concurrency; use headless or distributed runs only when the test environment and measurements support them.
5. Report throughput, latency percentiles, failures, resource context, command, and any untested scale or protocol risk.
