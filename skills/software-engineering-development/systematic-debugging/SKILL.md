---
name: systematic-debugging
description: Use when investigating bugs, test failures, build failures, regressions, unexpected behavior, or production incidents where the agent must find root cause before changing code.
---

# Systematic Debugging

Follow this workflow before proposing or applying a fix:

1. Reproduce the issue or identify the exact evidence that proves it exists.
2. Read the full error, stack trace, logs, failing assertion, or user-visible symptom.
3. Trace the failing path from entry point to data source and side effect.
4. Compare expected behavior with actual behavior at each boundary.
5. Form the smallest root-cause hypothesis that explains all observed evidence.
6. Test the hypothesis with a targeted command, log, query, or code inspection.
7. Only then make the smallest fix that addresses the root cause.
8. Verify through the same path that failed, and state any unverified risk.

Do not patch symptoms, widen conditions blindly, or call the work complete after only reading code.
