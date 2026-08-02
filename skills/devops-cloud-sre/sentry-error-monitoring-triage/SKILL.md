---
name: sentry-error-monitoring-triage
description: Use when instrumenting, debugging, or triaging Sentry error monitoring, including SDK setup, release and environment tagging, source maps, performance spans, alert routing, issue grouping, and regression analysis.
---

# Sentry Error Monitoring Triage

Use this workflow for Sentry work:

1. Identify the SDK, platform, release identifier, environment tags, DSN loading path, source map upload, and alert rules.
2. Separate instrumentation gaps, event volume noise, issue grouping, sourcemap resolution, release health, and product defects.
3. Preserve privacy by checking scrubbers, PII settings, breadcrumbs, request bodies, and custom context before adding fields.
4. Prefer stable tags, explicit release names, and trace propagation over ad hoc message parsing.
5. Use Sentry events as clues, then verify root cause in code, logs, traces, or a reproducible user flow.
6. Validate SDK configuration and source map or release upload commands when monitoring setup changes.
7. Report affected projects, environments, alert behavior, grouping changes, and unresolved observability gaps.

Do not treat a Sentry issue as fixed until the code path or configuration path has been verified.
