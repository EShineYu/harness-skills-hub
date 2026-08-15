---
name: istio-service-mesh-review
description: Use when reviewing, debugging, or planning Istio service mesh changes, including sidecars, gateways, virtual services, destination rules, mTLS, authorization policies, traffic shifting, and observability.
---

# Istio Service Mesh Review

Use this workflow for Istio changes:

1. Identify the Istio version, revision, mesh config, namespace labels, sidecar injection mode, gateways, ingress/egress, and affected workloads before changing mesh resources.
2. Trace request paths through listeners, virtual services, destination rules, subsets, retries, timeouts, circuit breakers, mTLS, and authorization policies.
3. Keep traffic routing deterministic: explicit host/port, subset selection, header/cookie matching, weighted splits, and failover with rollback evidence.
4. Review security posture: peer authentication, request authentication, authorization, external authorization, RBAC, and secret handling across namespaces.
5. Validate with proxy status, config dumps, metrics, access logs, and targeted traffic tests before changing production routing.
6. Report split-brain routing, permissive-to-strict migration gaps, missing retries, mTLS enforcement gaps, and untested workload paths separately.

Do not change live traffic routing, auth policies, or inject/remove sidecars without explicit authorization and a rollback plan.
