---
name: nginx-reverse-proxy-review
description: Use when designing, reviewing, or debugging NGINX reverse proxy and web server configuration, upstreams, TLS, headers, caching, rate limits, or request routing.
---

# NGINX Reverse Proxy Review

Review NGINX configuration from the request path to live behavior:

1. Trace the request through `server`, `location`, rewrite, upstream, proxy, and response-header rules.
2. Check directive context and inheritance, upstream timeouts, buffering, connection reuse, retries, health assumptions, and failure behavior.
3. Verify TLS termination, forwarded headers, host and scheme handling, body limits, access controls, and sensitive response leakage.
4. Review static-file and cache rules, compression, rate limits, logs, metrics, and correlation identifiers against the traffic profile.
5. Validate syntax with `nginx -t`, reload safely, and exercise representative requests with `curl` or an equivalent HTTP client.
6. Report configuration assumptions that depend on the deployment topology, DNS, certificates, or upstream application behavior.

Do not treat a passing `nginx -t` as proof that routing, security, or live upstream behavior is correct.
