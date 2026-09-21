---
name: nomad-workload-orchestration
description: Use when designing, reviewing, debugging, or operating HashiCorp Nomad jobs, task groups, scheduling, networking, service discovery, updates, autoscaling, and multi-region deployments.
---

# Nomad Workload Orchestration

1. Map the job, task groups, driver, resources, constraints, affinities, network and volume requirements, service registrations, secrets, and failure domain before changing a deployment.
2. Declare CPU, memory, disk, ports, health checks, restart behavior, rescheduling, update strategy, and placement rules from observed workload needs rather than scheduler defaults.
3. Coordinate service discovery, Consul, Vault, external dependencies, and multi-region or federation settings with explicit ownership, timeouts, and rollback behavior.
4. Diagnose failures through plan output, evaluations, allocation events, client health, driver logs, resource exhaustion, and the exact deployment version.
5. Validate a canary or bounded rollout, health checks, failover, stop behavior, and rollback with representative traffic before promoting a new job specification.

Do not force placement, drain nodes, purge allocations, or alter production jobs without confirmed capacity, blast radius, and recovery procedures.
