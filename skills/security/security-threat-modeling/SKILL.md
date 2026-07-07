---
name: security-threat-modeling
description: Use when reviewing architecture, new features, APIs, auth flows, data handling, third-party integrations, or deployment changes for security risks and mitigations.
---

# Security Threat Modeling

Analyze risk before implementation or release:

1. Define assets, trust boundaries, actors, and entry points.
2. Map sensitive data flows and persistence points.
3. Identify threats across auth, authorization, input validation, secrets, supply chain, logging, and availability.
4. Rank risks by impact, likelihood, and exploitability.
5. Propose concrete mitigations tied to code, config, tests, or operations.
6. Call out assumptions and areas needing specialist review.

Do not present a checklist as proof of security. Tie each risk to the system under review.
