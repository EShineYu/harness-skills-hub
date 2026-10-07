---
name: lighthouse-performance-audit
description: Use when auditing a web page or application for measurable performance, accessibility, SEO, and best-practice regressions with Lighthouse.
---

# Lighthouse Performance Audit

1. Define the target URL, device profile, authentication approach, and whether the run is local, preview, or production before measuring.
2. Run repeatable audits with the same throttling and cache conditions; compare diagnostic evidence instead of treating one score as a release gate.
3. Prioritize high-impact findings such as render-blocking work, oversized assets, LCP/INP/CLS regressions, inaccessible controls, and broken metadata.
4. Turn approved findings into small changes with a measurable before/after result, preserving any accepted performance budgets.
5. Keep credentials, production mutations, and third-party submission data out of audit artifacts.

Do not claim a field-performance improvement from Lighthouse lab data alone.
