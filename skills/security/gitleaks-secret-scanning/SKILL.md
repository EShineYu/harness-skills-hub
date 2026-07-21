---
name: gitleaks-secret-scanning
description: Use when adding, running, or triaging Gitleaks secret scans for repositories, commits, pull requests, CI gates, allowlists, baselines, false positives, or credential remediation.
---

# Gitleaks Secret Scanning

Use Gitleaks as a credential exposure control with clear remediation evidence:

1. Identify the scan scope: working tree, staged diff, commit range, branch, full history, archive, or CI pull request.
2. Record the Gitleaks version, config file, rules, allowlists, baseline, redaction behavior, and exit-code policy.
3. Preserve finding fingerprints, paths, commit IDs, rule IDs, entropy/context, and whether the secret is live.
4. Triage findings into real exposure, test fixture, false positive, generated artifact, or accepted risk with owner-visible rationale.
5. For real secrets, rotate/revoke credentials and remove exposure from history only with an explicit migration plan.
6. Re-run the same scan after changes and report unresolved findings explicitly.

Do not hide findings with broad allowlists before confirming whether the credential was valid or exposed.
