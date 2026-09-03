---
name: google-workspace-cli-automation
description: Use when planning or operating Google Workspace workflows with the gws CLI across Drive, Gmail, Calendar, Sheets, Docs, Chat, and Admin APIs.
---

# Google Workspace CLI Automation

1. Confirm the Workspace account, authorized scope, target organization, data owner, intended API action, dry-run availability, and whether the request changes external data before execution.
2. Use the narrowest service and OAuth scopes needed for the task; keep personal, shared-drive, delegated, service-account, and administrator authority distinct.
3. Inspect request and response schemas and use dry runs, limited page sizes, filters, and idempotency checks before broad reads, sends, edits, sharing changes, or deletes.
4. Treat email, calendar, chat, document edits, permission changes, and Admin actions as user-visible side effects: show the exact audience, payload summary, time zone, and rollback or correction plan.
5. Store credentials only in approved local secret storage, rotate or revoke when exposure is suspected, and keep exported credentials outside repositories and logs.
6. Report the authorized identity class, scopes, action count, object identifiers or redacted links, dry-run or execution result, failures, and remaining follow-up.

Never expose OAuth tokens, client secrets, service-account keys, raw exported credentials, private document contents, or unredacted user data.
