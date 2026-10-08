---
name: plane-project-work-management
description: Use when integrating, automating, reviewing, or operating Plane work items, cycles, modules, triage, and project-management workflows.
---

# Plane Project Work Management

1. Confirm the workspace, project, actor permissions, work-item fields, workflow states, and intended business outcome before reading or mutating Plane data.
2. Use explicit filters, pagination, and stable external identifiers; make create or update integrations idempotent and avoid broad default queries.
3. Preserve human ownership for prioritization, assignment, escalation, and irreversible bulk changes; require confirmation before mass edits or deletions.
4. Validate imported or generated work-item content for tenant boundaries, sensitive data, malformed links, and misleading status changes.
5. Test empty projects, duplicated events, permission denial, rate limits, partial pagination, and retry behavior with a non-production workspace where possible.
6. Record synchronization ownership, error handling, audit trail, rollback, and monitoring expectations.

Do not treat a successful API response as proof that the intended work-management state was reached.
