---
name: tailscale-zero-trust-network-access
description: Use when designing, reviewing, or troubleshooting Tailscale identity-based network access, ACLs, and device posture.
---

# Tailscale Zero-Trust Network Access

1. Identify the human or workload identity, source device posture, destination service, port, environment, and expiry requirement for every proposed access path.
2. Express least privilege with named groups, tags, grants, and destination scopes; avoid broad network ranges, shared identities, and rules whose intent cannot be audited.
3. Separate interactive-user, server, and CI identities. Use short-lived, scoped credentials and never place auth keys or sensitive network inventory in repository files or agent transcripts.
4. Validate policy changes using one allowed and one denied path from representative devices, then inspect the effective policy and access logs before broadening access.
5. Document ownership, offboarding, key rotation, device approval, and rollback for the changed path; review temporary exceptions on a fixed expiry.

Do not use connectivity success as evidence that authorization boundaries are correct.
