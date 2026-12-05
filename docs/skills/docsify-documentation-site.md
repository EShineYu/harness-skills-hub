# docsify-documentation-site

## 中文

用途：创建、审查或维护 Docsify 静态文档站点及其导航、插件和部署路径。

客户端：Codex、Claude Code 可复制下方单个目录。Cursor、Gemini CLI、Windsurf、Continue、Cline、Roo Code、Aider 按支持的规则或只读上下文加载 `SKILL.md`；未验证原生自动发现。

安装示例：从仓库根目录执行，只选所需客户端；目标须不存在（含悬空链接）。已有安装先比较文件；复制 skill 不会安装站点工具。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/docsify-documentation-site" && test ! -L "$HOME/.codex/skills/docsify-documentation-site" && cp -R skills/docs-knowledge/docsify-documentation-site "$HOME/.codex/skills/docsify-documentation-site"
```

```bash
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/docsify-documentation-site" && test ! -L "$HOME/.claude/skills/docsify-documentation-site" && cp -R skills/docs-knowledge/docsify-documentation-site "$HOME/.claude/skills/docsify-documentation-site"
```

来源证据：[docsifyjs/docsify](https://github.com/docsifyjs/docsify)，检查时 stars 为 31624，时间 2026-12-05T09:34:03.481817+00:00；实时证据见 [GitHub API](https://api.github.com/repos/docsifyjs/docsify)。

官方文档：[Docsify Documentation](https://docsify.js.org/)。

完整客户端说明：[客户端安装指南](../../installers/client-install.md)。

## English

Purpose: create, review, or maintain a Docsify static documentation site, including navigation, plugins, and deployment paths.

Clients: copy the single folder below for Codex or Claude Code. In Cursor, Gemini CLI, Windsurf, Continue, Cline, Roo Code and Aider, load `SKILL.md` through supported rules or read-only context; native discovery is unverified.

Install example: run from the repository root for the selected client. The destination must be absent, including dangling symlinks. Compare existing installations first; copying a skill does not install site tooling.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/docsify-documentation-site" && test ! -L "$HOME/.codex/skills/docsify-documentation-site" && cp -R skills/docs-knowledge/docsify-documentation-site "$HOME/.codex/skills/docsify-documentation-site"
```

```bash
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/docsify-documentation-site" && test ! -L "$HOME/.claude/skills/docsify-documentation-site" && cp -R skills/docs-knowledge/docsify-documentation-site "$HOME/.claude/skills/docsify-documentation-site"
```

Source evidence: [docsifyjs/docsify](https://github.com/docsifyjs/docsify), with 31624 stars at 2026-12-05T09:34:03.481817+00:00; live evidence is available from the [GitHub API](https://api.github.com/repos/docsifyjs/docsify).

Official documentation: [Docsify Documentation](https://docsify.js.org/).

Full client guidance: [Client Install Guide](../../installers/client-install.md).
