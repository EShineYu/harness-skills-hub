---
name: gitleaks-secret-scanning
description: Use when adding or auditing Gitleaks secret scanning, baselines, allowlists, CI checks, pre-commit hooks, and leaked-secret remediation workflows.
---

# Gitleaks Secret Scanning

Use this workflow for secret-scanning work with Gitleaks:

1. Identify the scan scope, protected branches, CI system, pre-commit hooks, baseline policy, and secret rotation expectations.
2. Separate true positives, generated fixtures, test credentials, documentation examples, and known false positives.
3. Prefer narrow allowlists with paths, commits, regexes, or stopwords that explain why a finding is safe.
4. Treat confirmed secrets as incident work: preserve evidence, avoid printing secret values, rotate credentials, and remove exposure.
5. Keep baselines temporary and reviewable; do not use them to hide new findings.
6. Verify with the same Gitleaks command used by CI and a focused local scan for changed files when possible.
7. Report unrotated credentials, broad allowlists, skipped paths, and any policy decisions still needed.

Do not paste detected secrets into issues, logs, commits, or final reports.
