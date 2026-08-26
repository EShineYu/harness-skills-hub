---
name: cilium-ebpf-network-security
description: Use when designing or troubleshooting Cilium eBPF networking, Kubernetes network policy, service connectivity, or Hubble observability.
---

# Cilium eBPF Network Security

Use this workflow for Cilium operations:

1. Establish cluster, node, Cilium version, datapath mode, affected workloads, and traffic direction before changing policy.
2. Inspect endpoint identity, labels, services, routes, kube-proxy replacement, and Hubble flows to locate the first broken hop.
3. Design least-privilege policies from observed legitimate flows; account for DNS, health checks, host traffic, and namespace boundaries.
4. Check eBPF maps, agent health, MTU, encryption, load-balancing, and kernel compatibility when behavior differs by node.
5. Validate allow and deny paths from representative workloads, then monitor drops, latency, and policy drift.
6. Document commands, flow evidence, rollout/rollback steps, and assumptions about cluster-wide impact.

Do not apply broad allow-all policies as a permanent fix.
