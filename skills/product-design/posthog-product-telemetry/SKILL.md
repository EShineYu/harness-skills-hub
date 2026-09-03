---
name: posthog-product-telemetry
description: Use when designing, reviewing, or operating PostHog product analytics, event instrumentation, feature flags, experiments, session replay, and dashboards.
---

# PostHog Product Telemetry

1. Define the product decision, owner, success metric, population, privacy basis, and retention window before adding an event, flag, replay, or experiment.
2. Maintain an event contract with stable names, properties, types, identity rules, versioning, and ownership; distinguish anonymous, identified, server, and client events.
3. Capture only data necessary for the decision, suppress sensitive input and private content, and verify consent, regional routing, access roles, retention, and deletion behavior.
4. Configure feature flags and experiments with explicit targeting, exposure events, guardrails, rollout percentage, prerequisites, and an immediate rollback control.
5. Validate instrumentation with representative test identities and inspect event order, duplicates, missing properties, attribution, and dashboard filters before trusting a result.
6. Report the decision supported, event or flag contract, privacy controls, validation evidence, rollout state, metric caveats, and rollback owner.

Never collect or expose passwords, tokens, full payment data, private message content, or unnecessary personal data in telemetry, replay, logs, screenshots, or prompts.
