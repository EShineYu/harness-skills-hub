---
name: kubernetes-certificate-lifecycle
description: Use when configuring, reviewing, or operating cert-manager issuers, certificates, ACME challenges, renewal, and Kubernetes TLS secret delivery.
---

# Kubernetes Certificate Lifecycle

1. Identify every hostname, workload, namespace, ingress or gateway consumer, issuing CA, and target secret before changing a certificate resource.
2. Choose the narrowest suitable Issuer or ClusterIssuer, document the trust boundary, and keep private-key algorithms, key rotation, and DNS or HTTP challenge access aligned with policy.
3. Review Certificate, CertificateRequest, Order, and Challenge status together; distinguish an issuance failure from propagation, authorization, rate-limit, or workload-reload failures.
4. Make renewal safe by checking `renewBefore`, secret consumers, rollout behavior, certificate overlap, and a tested fallback certificate before the existing one expires.
5. Promote issuer and certificate changes through a non-production cluster or namespace first, then observe issued secret metadata and representative TLS handshakes without exposing private keys.
6. Report hostnames, issuer, certificate status, expiry and renewal window, consumer rollout result, and any remaining trust or recovery risk.

Never print, commit, copy into chat, or broaden access to private keys, ACME account keys, or Kubernetes TLS secrets.
