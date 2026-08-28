---
name: teleport-infrastructure-access
description: Use when designing, operating, or reviewing Teleport access for SSH, Kubernetes, databases, applications, machine identity, or audited sessions.
---

# Teleport Infrastructure Access

1. Map users, roles, traits, trusted clusters, agents, join methods, proxies, and target resources before changing access policy.
2. Enforce least privilege with short-lived certificates, MFA, device or network constraints, and explicit session or database permissions.
3. Protect join tokens, identity keys, recovery codes, and cloud credentials; keep secrets out of roles, logs, recordings, and committed configuration.
4. Check certificate TTLs, clock and proxy reachability, agent labels, session recording, audit export, and break-glass or revocation procedures.
5. Test login, denied access, revocation, resource discovery, and audit evidence from representative clients before rollout.

Do not grant wildcard roles or distribute long-lived join credentials as a shortcut for connectivity problems.
