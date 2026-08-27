---
name: nodejs-best-practices-review
description: Use when reviewing or designing Node.js services for maintainability, reliability, performance, security, and production operations.
---

# Node.js Best Practices Review

1. Establish runtime, module system, framework, deployment model, traffic profile, and failure budget before judging a change.
2. Review boundaries, async control flow, error propagation, input validation, configuration, logging, and graceful shutdown.
3. Check dependency, security, performance, and observability implications with concrete repository evidence.
4. Prefer small, testable modules and explicit contracts; identify blocking I/O, unbounded work, and hidden global state.
5. Report findings by impact with reproduction evidence and a practical remediation or verification step.

Do not apply generic JavaScript advice without checking the service's actual runtime and operational constraints.
