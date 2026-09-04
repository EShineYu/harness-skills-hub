---
name: wazuh-security-operations
description: Use when designing, reviewing, tuning, or operating Wazuh agents, managers, rules, decoders, alerts, vulnerability detection, file integrity monitoring, and incident triage.
---

# Wazuh Security Operations

Use this workflow for Wazuh security operations:

1. Establish the monitored assets, agent enrollment and health, manager and indexer topology, log sources, data-retention policy, alert owner, and incident severity model.
2. Trace an alert through source event, decoder, rule, enrichment, index, dashboard, and notification path before changing detection behavior.
3. Tune rules with representative benign and malicious samples, explicit scope, ownership, expiry, and regression checks; measure false positives and false negatives separately.
4. Protect agent keys, API credentials, event payloads, endpoint identifiers, and investigation artifacts according to the incident-handling policy.
5. Verify detection coverage, alert delivery, dashboard visibility, and response handoff after a configuration change; preserve evidence needed for audit or forensics.
6. Report affected agents, detection changes, validation evidence, exceptions, and unresolved exposure.

Never globally silence a rule or remove endpoint visibility merely to reduce alert volume without a documented risk decision.
