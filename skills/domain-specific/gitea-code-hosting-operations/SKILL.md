---
name: gitea-code-hosting-operations
description: Use when designing, reviewing, administering, or troubleshooting Gitea repositories, Actions, access control, runners, packages, webhooks, and self-hosted Git workflows.
---

# Gitea Code Hosting Operations

1. Map repositories, organizations, teams, protected branches, deploy keys, tokens, runners, package registries, and webhook consumers before changing access or automation.
2. Apply least privilege to users, teams, OAuth applications, Actions secrets, and runners; separate administrative credentials from deployment credentials.
3. Trace the commit-to-build-to-release path, including branch rules, Actions permissions, artifacts, packages, webhooks, and external mirrors.
4. Reproduce failures with the same Gitea version, runner image, event payload, permissions, and network path; inspect audit events and job logs.
5. Roll out instance, repository, and migration changes incrementally with backups, health checks, rollback steps, and a documented owner for recovery.

Do not expose runner tokens, grant repository write access to untrusted automation, or migrate repositories without verifying refs, issues, releases, packages, and webhooks.
