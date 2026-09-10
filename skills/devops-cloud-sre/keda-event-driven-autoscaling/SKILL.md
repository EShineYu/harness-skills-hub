---
name: keda-event-driven-autoscaling
description: Use when designing, reviewing, operating, or troubleshooting KEDA event-driven autoscaling, ScaledObjects, ScaledJobs, triggers, authentication, and workload capacity.
---

# KEDA Event-Driven Autoscaling

Use this workflow for KEDA scaling:

1. Identify the workload, trigger source, queue or metric semantics, ownership, minimum and maximum replicas, target values, polling interval, cooldown, and fallback behavior.
2. Validate trigger credentials, network access, secret ownership, TLS settings, and namespace-scoped authentication before changing scale configuration.
3. Check the interaction with Kubernetes resource requests, HPA behavior, cluster capacity, disruption budgets, startup time, and downstream rate limits.
4. Test scale-out, scale-in, missing-metric, authentication-failure, and backlog-recovery paths with observable trigger and workload metrics.
5. Record the expected event rate, scaling envelope, alerts, manual override process, and rollback procedure.

Do not raise replica limits or lower trigger thresholds without verifying downstream capacity and failure containment.
