---
name: semgrep-security-scanning
description: Use when adding, running, reviewing, or triaging Semgrep static-analysis rules for security, supply-chain, code-quality, CI gating, false positives, or custom rule development.
---

# Semgrep Security Scanning

Use Semgrep as a focused static-analysis surface:

1. Identify the target languages, rule packs, custom rules, CI gate, and files intentionally excluded from scanning.
2. Run the smallest relevant Semgrep command first and preserve the finding identifiers, paths, and matched code.
3. Triage each finding for exploitability, data flow, trust boundary, and reachable runtime path.
4. Separate real vulnerabilities, defense-in-depth findings, false positives, and rules that need tuning.
5. For custom rules, add positive and negative examples and test them with Semgrep's rule test workflow when available.
6. Report severity, evidence, fix location, residual risk, and any findings requiring specialist review.

Do not suppress findings globally before proving why the rule is noisy for this codebase.
