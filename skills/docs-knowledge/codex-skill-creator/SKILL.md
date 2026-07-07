---
name: codex-skill-creator
description: Use when creating, reviewing, or improving Codex-compatible skills with SKILL.md frontmatter, concise trigger descriptions, bundled resources, and optional installation metadata.
---

# Codex Skill Creator

Create skills as small capability packages:

1. Clarify the task family and concrete triggers.
2. Choose a lowercase kebab-case skill name.
3. Keep `SKILL.md` frontmatter to `name` and `description`.
4. Put only essential runtime instructions in `SKILL.md`.
5. Move large details into `references/`, deterministic helpers into `scripts/`, and reusable assets into `assets/`.
6. Validate the skill by reading it as a fresh agent would.
7. Keep human installation and usage docs outside the runtime body when they are not needed by the agent.

Optimize for accurate triggering and low context cost.
