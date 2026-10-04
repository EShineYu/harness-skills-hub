---
name: kubeshark-kubernetes-network-observability
description: Use when investigating Kubernetes service traffic, API behavior, or incidents with Kubeshark queries, captures, and MCP tools.
---

# Kubeshark Kubernetes Network Observability

Investigate traffic with a bounded capture workflow:

1. Define the cluster, namespaces, workloads, protocol, incident window, privacy boundary, and question before starting a capture.
2. Verify Kubeshark installation, RBAC, eBPF/runtime prerequisites, retention, and whether payload or TLS visibility is authorized for the target environment.
3. Start with narrow KFL or MCP queries and correlate Kubernetes identity, API requests, responses, and timing; expand scope only when evidence requires it.
4. Redact credentials and personal data, preserve query text and timestamps, and export only the packets or payloads needed for diagnosis.
5. Reproduce the failure or remediation, compare before/after traffic, and close captures or snapshots when the investigation ends.

Do not collect, decrypt, or share traffic outside the approved cluster and data scope.
