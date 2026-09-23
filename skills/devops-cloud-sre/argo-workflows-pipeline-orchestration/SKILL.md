---
name: argo-workflows-pipeline-orchestration
description: Use when designing, reviewing, debugging, or operating Argo Workflows on Kubernetes, including DAGs, templates, artifacts, retries, parameters, scheduling, and CI or data pipelines.
---

# Argo Workflows Pipeline Orchestration

1. Model workflow inputs, outputs, dependencies, templates, artifacts, service accounts, resource requests, and namespace boundaries before changing a workflow.
2. Choose steps or DAGs deliberately; make parameters, fan-out, synchronization, retries, timeouts, exit handlers, and failure semantics explicit.
3. Keep artifact repositories, secrets, image provenance, pod security, and workflow-level RBAC aligned with the data sensitivity and execution environment.
4. Diagnose failures from workflow status, node messages, pod events, logs, artifact availability, scheduling, and controller configuration rather than rerunning blindly.
5. Validate representative parallelism, retries, cancellation, cleanup, idempotency, and cost before promoting a workflow to production.

Do not grant broad service-account permissions, retry non-idempotent steps, or delete failed workflows before preserving the evidence needed for recovery.
