# openapi-contract-review

## 中文

用途：创建、审查或排查 OpenAPI 规范、API 契约、schema 兼容性、生成客户端和文档漂移。

适合安装到：Codex、Claude Code、Cursor、Gemini CLI、Windsurf、Continue、Cline、Roo Code、Aider。

安装示例：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/docs-knowledge/openapi-contract-review ~/.codex/skills/openapi-contract-review
cp -R skills/docs-knowledge/openapi-contract-review ~/.claude/skills/openapi-contract-review
```

来源证据：[`OAI/OpenAPI-Specification`](https://github.com/OAI/OpenAPI-Specification)，检查时 stars 为 `31329`，时间 `2026-11-22T09:34:45.394026+00:00`；实时证据见 [GitHub API](https://api.github.com/repos/OAI/OpenAPI-Specification)。

官方文档：[OpenAPI Specification](https://spec.openapis.org/)。

客户端边界：Codex、Claude Code 提供单目录复制示例；其他客户端按[客户端安装说明](../../installers/client-install.md)加载所选 `SKILL.md`。本次仅验证隔离目录复制，未验证客户端原生发现、实际 API 契约校验、浏览器交互或 SDK 生成。复制前确认目标目录不存在，避免重复嵌套或覆盖。

## English

Purpose: use this skill to create, review, or debug OpenAPI specifications, API contracts, schema compatibility, generated clients, and documentation drift.

Recommended clients: Codex, Claude Code, Cursor, Gemini CLI, Windsurf, Continue, Cline, Roo Code, Aider.

Install example:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/docs-knowledge/openapi-contract-review ~/.codex/skills/openapi-contract-review
cp -R skills/docs-knowledge/openapi-contract-review ~/.claude/skills/openapi-contract-review
```

Source evidence: [`OAI/OpenAPI-Specification`](https://github.com/OAI/OpenAPI-Specification), `31329` stars at `2026-11-22T09:34:45.394026+00:00`; see the [GitHub API](https://api.github.com/repos/OAI/OpenAPI-Specification) for live evidence.

Official documentation: [OpenAPI Specification](https://spec.openapis.org/).

Client scope: Codex and Claude Code have single-folder copy examples; other clients load the selected `SKILL.md` using the [client install guide](../../installers/client-install.md). This run validates isolated folder copies only; native client discovery, actual API contract validation, browser interaction, and SDK generation are unverified. Ensure the destination does not exist before copying to avoid nesting or overwriting an existing installation.
