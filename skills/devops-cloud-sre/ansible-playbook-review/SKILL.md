---
name: ansible-playbook-review
description: Use when authoring, repairing, or reviewing Ansible playbooks, roles, inventories, handlers, variables, idempotency, secrets, or deployment automation.
---

# Ansible Playbook Review

Use this workflow for Ansible automation:

1. Identify the target hosts, inventory source, role layout, variable precedence, secrets handling, and execution command.
2. Check idempotency, check-mode behavior, handlers, changed status, retries, privilege escalation, and rollback expectations.
3. Prefer built-in modules and explicit task names over shell commands unless shell behavior is required and guarded.
4. Keep variables scoped and documented; avoid leaking secrets into logs, facts, templates, or committed inventory.
5. Review ordering, tags, conditionals, loops, templates, and platform assumptions for deterministic deployment.
6. Validate with syntax checks, linting, check mode, or a narrow dry run when the environment supports it.
7. Report operational impact, verification command, hosts affected, and any manual rollback or access assumptions.

Do not mark a playbook safe until repeat runs converge without unintended changes.
