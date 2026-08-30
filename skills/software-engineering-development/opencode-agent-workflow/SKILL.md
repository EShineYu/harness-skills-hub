---
name: opencode-agent-workflow
description: Use when configuring or operating OpenCode as a repository-aware coding agent with scoped instructions and safe tool access.
---

# OpenCode Agent Workflow

1. Read the repository's existing agent instructions, OpenCode configuration, tests, and local conventions before proposing a change; resolve instruction precedence explicitly.
2. Frame each task with scope, acceptance evidence, affected paths, constraints, and a bounded verification plan before granting write-capable tools.
3. Select the smallest suitable agent role, model, and tool set. Separate exploration, implementation, review, and release decisions when their authority or risk differs.
4. Protect secrets and external side effects with scoped permissions and redacted logs; inspect generated commands before allowing destructive, networked, or production-facing actions.
5. Review the diff and run proportional checks after each material change. Record what was verified, what remains unverified, and the exact next action for unresolved risks.

Do not turn a broad natural-language request into unrestricted repository or production access.
