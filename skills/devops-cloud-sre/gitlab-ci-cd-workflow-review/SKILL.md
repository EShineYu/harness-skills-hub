---
name: gitlab-ci-cd-workflow-review
description: Use when designing, reviewing, debugging, or operating GitLab CI/CD pipelines, runners, environments, artifacts, releases, and deployment approvals.
---

# GitLab CI/CD Workflow Review

1. Trace stages, jobs, rules, variables, runner tags, artifacts, caches, environments, approvals, and deployment targets before changing a pipeline.
2. Make dependencies, interruptibility, retry policy, resource classes, protected branches/environments, and manual gates explicit; avoid hidden coupling through shared runners or mutable tags.
3. Scope tokens and variables to the smallest job, mask secrets, validate untrusted merge-request inputs, and treat artifacts, caches, and logs as data-exposure boundaries.
4. Reproduce failures with the same image, service dependencies, variables, and runner class; inspect job traces, artifact expiry, cache keys, and deployment history.
5. Roll out pipeline changes incrementally, verify build/test/security/release evidence, and document rollback, environment ownership, and recovery for partial deployments.

Do not execute merge-request code with production credentials, use mutable `latest` images for reproducible releases, or delete artifacts and environments before confirming audit and rollback needs.
