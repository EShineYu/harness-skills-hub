---
name: crowdsec-runtime-protection
description: Use when designing, reviewing, tuning, or operating CrowdSec log acquisition, parsers, scenarios, decisions, bouncers, remediation policies, and runtime threat protection.
---

# CrowdSec Runtime Protection

Use this workflow for CrowdSec protection work:

1. Map protected entry points, log sources, acquisition status, parsers, scenarios, decisions, bouncers, enforcement locations, allowlists, and incident owners.
2. Trace representative traffic from raw logs through parsing, scenario evaluation, decision creation, and bouncer enforcement before changing a detection or remediation policy.
3. Use narrow scopes, explicit duration, a tested exception path, and owner-reviewed allowlists for remediation; distinguish observation-only signals from blocking actions.
4. Test expected attacks, legitimate high-volume traffic, proxy and NAT behavior, IPv4/IPv6, and rollback of an enforcement decision in a non-production or controlled scope.
5. Avoid leaking raw access logs, IP intelligence, API keys, bouncer credentials, or user-identifying data in tickets and reports.
6. Report coverage, enforcement point, decision lifetime, false-positive evidence, rollback readiness, and remaining exposed paths.

Never add a broad CIDR, network, or global blocking rule without explicit authorization and a verified emergency rollback path.
