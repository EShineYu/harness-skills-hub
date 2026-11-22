# swagger-ui-api-documentation

## 中文

用途：用于配置、审查、排查或发布 Swagger UI API 文档，覆盖 OpenAPI 加载、部署、认证、request interception、CORS、主题和文档可用性。

适合安装到：Codex、Claude Code、Cursor、Gemini CLI、Windsurf、Continue、Cline、Roo Code、Aider。

安装示例：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/docs-knowledge/swagger-ui-api-documentation ~/.codex/skills/swagger-ui-api-documentation
cp -R skills/docs-knowledge/swagger-ui-api-documentation ~/.claude/skills/swagger-ui-api-documentation
```

来源证据：[`swagger-api/swagger-ui`](https://github.com/swagger-api/swagger-ui)，检查时 stars 为 `29089`，时间 `2026-11-22T09:34:45.943338+00:00`；实时证据见 [GitHub API](https://api.github.com/repos/swagger-api/swagger-ui)。

官方文档：[Swagger UI](https://swagger.io/tools/swagger-ui/)。

客户端边界：Codex、Claude Code 提供单目录复制示例；其他客户端按[客户端安装说明](../../installers/client-install.md)加载所选 `SKILL.md`。本次仅验证隔离目录复制，未验证客户端原生发现、实际 API 契约校验、浏览器交互或 SDK 生成。复制前确认目标目录不存在，避免重复嵌套或覆盖。

## English

Purpose: configure, review, debug, or publish Swagger UI API documentation, including OpenAPI loading, deployment, authentication, request interception, CORS, theming, and documentation usability.

Recommended clients: Codex, Claude Code, Cursor, Gemini CLI, Windsurf, Continue, Cline, Roo Code, Aider.

Install example:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/docs-knowledge/swagger-ui-api-documentation ~/.codex/skills/swagger-ui-api-documentation
cp -R skills/docs-knowledge/swagger-ui-api-documentation ~/.claude/skills/swagger-ui-api-documentation
```

Source evidence: [`swagger-api/swagger-ui`](https://github.com/swagger-api/swagger-ui), with `29089` stars at `2026-11-22T09:34:45.943338+00:00`; see the [GitHub API](https://api.github.com/repos/swagger-api/swagger-ui) for live evidence.

Official documentation: [Swagger UI](https://swagger.io/tools/swagger-ui/).

Client scope: Codex and Claude Code have single-folder copy examples; other clients load the selected `SKILL.md` using the [client install guide](../../installers/client-install.md). This run validates isolated folder copies only; native client discovery, actual API contract validation, browser interaction, and SDK generation are unverified. Ensure the destination does not exist before copying to avoid nesting or overwriting an existing installation.
