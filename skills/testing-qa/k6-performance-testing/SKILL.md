---
name: k6-performance-testing
description: Use when designing, implementing, reviewing, or troubleshooting k6 load tests, workload models, thresholds, scenarios, performance baselines, or CI performance gates.
---

# k6 Performance Testing

Use this workflow for evidence-driven performance testing:

1. Define the user journey, target environment, test type, expected traffic, service-level objectives, and stop conditions before writing the script.
2. Choose an open or closed workload model that matches production traffic; document arrival rate, virtual users, stages, duration, and test-data assumptions.
3. Add checks for functional correctness and thresholds for performance outcomes. Treat checks and thresholds as different controls.
4. Isolate setup from measured traffic, parameterize endpoints and credentials, and avoid embedding secrets or destructive production actions.
5. Run a small smoke test first, then the intended load profile while monitoring the load generator and system under test.
6. Report k6 version, scenario, environment, percentile metrics, error rate, threshold results, bottlenecks, and comparison baseline.

Do not claim capacity from a test whose generator was saturated or whose workload does not represent the intended traffic.
