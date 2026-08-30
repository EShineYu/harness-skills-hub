---
name: uptime-kuma-service-monitoring
description: Use when designing, reviewing, or troubleshooting Uptime Kuma monitors, status pages, and incident notifications.
---

# Uptime Kuma Service Monitoring

1. Establish each monitor's owner, user-visible dependency, expected availability, and safe probe behavior before changing its type, interval, retry count, or notification route.
2. Use the narrowest monitor that proves the service contract: verify the target, protocol, accepted status or content, latency budget, certificate expectation, and false-positive risk.
3. Keep credentials, tokens, and private endpoints out of monitor names, public status pages, and diagnostic output; use the platform's protected configuration mechanisms.
4. Stage a representative test monitor before changing production coverage, then verify both a healthy result and a controlled failure notification without disrupting the service.
5. Review grouping, tags, maintenance windows, escalation ownership, and status-page visibility after changes; remove obsolete monitors only after their replacement has proven stable.

Do not equate a reachable TCP port with an application-level service being healthy.
