---
name: nuclei-security-template-scanning
description: Use when planning, reviewing, or interpreting authorized Nuclei template scans for application, API, cloud, network, or configuration vulnerabilities.
---

# Nuclei Security Template Scanning

Use this workflow for authorized Nuclei scanning:

1. Confirm written authorization, asset scope, environment, time window, rate limits, and prohibited test classes before selecting targets or templates.
2. Pin or record the Nuclei and template versions, then select only templates relevant to the approved assets and risk level.
3. Start with safe, non-destructive checks and bounded concurrency. Exclude intrusive templates unless their use is explicitly authorized.
4. Treat a finding as a lead: inspect matcher and extractor evidence, rule out redirects, generic error pages, and environmental false positives, then reproduce safely.
5. Keep scan output, request evidence, and any discovered credentials within the approved security boundary; redact sensitive values in reports.
6. Report affected asset, template ID and version, evidence, confidence, remediation, and retest result separately from scanner severity.

Do not scan unapproved assets, bypass rate limits, or use exploit-oriented templates without explicit authorization.
