---
name: zaproxy-web-security-scanning
description: Use when planning, reviewing, or triaging authorized OWASP ZAP web-application security scans, including scope, authentication, passive and active scan policy, alerts, false positives, and remediation verification.
---

# ZAP Web Security Scanning

Use this workflow for authorized ZAP work:

1. Confirm written authorization, target scope, excluded paths, environment, rate limits, test accounts, data-handling rules, and an owner for incident response.
2. Start with application discovery and passive scanning; configure context, authentication, session handling, API definitions, and allowlists before considering an active scan.
3. Enable active rules only with explicit approval for the target environment, and bound concurrency, request rate, destructive actions, and credential privileges.
4. Triage alerts with request and response evidence, reproduction steps, affected authorization context, exploitability, business impact, and false-positive rationale.
5. Retest remediations against the approved scope and report coverage, scan configuration, unresolved alerts, and paths that were excluded or not authenticated.

Do not scan unapproved targets or enable active attacks by default.
