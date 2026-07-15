---
name: trivy-security-scan
description: Use when scanning or triaging container images, filesystems, repositories, IaC, dependencies, secrets, or SBOMs with Trivy-style security workflows.
---

# Trivy Security Scan

Use security scans as triage evidence, not final judgment:

1. Identify the scan target, artifact type, environment, severity policy, and release gate.
2. Choose the relevant scanners for vulnerabilities, misconfiguration, secrets, licenses, or SBOM output.
3. Run the narrowest reproducible scan first and record the command, database freshness, and target digest or commit.
4. Triage findings by reachability, exploitability, fix availability, business exposure, and false-positive evidence.
5. Prefer dependency upgrades, base-image changes, config fixes, or explicit ignore records with expiry and rationale.
6. Re-run the scan after fixes and report remaining accepted risk separately from unresolved risk.

Do not hide vulnerabilities with broad ignores. Every suppression needs a reason, owner, and review path.
