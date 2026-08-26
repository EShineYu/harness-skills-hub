---
name: mitmproxy-http-debugging
description: Use when authorized debugging, inspecting, replaying, or scripting HTTP and HTTPS traffic with mitmproxy.
---

# mitmproxy HTTP Debugging

Use this workflow for mitmproxy sessions:

1. Confirm written authorization, target scope, test environment, and data-retention limits before intercepting traffic.
2. Configure the least-privileged proxy mode and certificates; never bypass TLS verification or access controls without an explicit test reason.
3. Capture a minimal flow, redact tokens, cookies, credentials, and personal data, then inspect methods, headers, payloads, timing, and status codes.
4. Reproduce one hypothesis at a time with replay, inline scripts, or filters; preserve a clear before/after comparison.
5. Validate fixes against representative requests and confirm that sensitive flows are excluded from saved artifacts and logs.
6. Report scope, commands, redactions, observed evidence, and untested attack paths.

Never use this skill for traffic interception outside an authorized scope.
