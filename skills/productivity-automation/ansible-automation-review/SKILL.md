---
name: ansible-automation-review
description: Use when writing, reviewing, or debugging Ansible playbooks, roles, inventories, collections, idempotency, handlers, variables, templates, deployment automation, or CI checks.
---

# Ansible Automation Review

Use Ansible as declarative automation with explicit inventory and idempotency boundaries:

1. Identify the target inventory, groups, variables, secrets source, connection method, privilege escalation, and execution environment.
2. Read playbooks, roles, handlers, templates, collections, requirements, ansible.cfg, and CI lint/test commands before editing.
3. Check idempotency, changed status, handlers, tags, check mode, diff mode, retries, failure conditions, and rollback expectations.
4. Keep variable precedence and defaults visible; avoid hidden coupling across group vars, host vars, and role defaults.
5. Validate with syntax checks, ansible-lint, molecule, check mode, or a scoped dry run when the environment supports it.
6. Report affected hosts, tasks changed, skipped tasks, secrets handling, and manual deployment steps.

Do not mark automation safe until repeat execution behavior is understood.
