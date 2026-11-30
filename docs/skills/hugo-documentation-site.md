# hugo-documentation-site

## 中文

用途：创建、审查和排查 Hugo 文档与内容站点，覆盖 front matter、模板、分类法、modules、多语言路由和构建。

客户端：Codex、Claude Code 可按以下命令复制单个目录；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf、Aider 请按各自支持的规则或只读上下文加载 `SKILL.md`。本轮未验证原生发现。

安装示例：从仓库根目录执行，目标目录须不存在（包括符号链接）；已安装时先人工比较。复制 skill 不会安装其依赖工具。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/hugo-documentation-site" && test ! -L "$HOME/.codex/skills/hugo-documentation-site" && cp -R skills/docs-knowledge/hugo-documentation-site "$HOME/.codex/skills/hugo-documentation-site"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/hugo-documentation-site" && test ! -L "$HOME/.claude/skills/hugo-documentation-site" && cp -R skills/docs-knowledge/hugo-documentation-site "$HOME/.claude/skills/hugo-documentation-site"
```

来源证据：[gohugoio/hugo](https://github.com/gohugoio/hugo)，检查时 stars 为 90603，时间 2026-11-30T09:35:20.232855+00:00；实时证据见 [GitHub API](https://api.github.com/repos/gohugoio/hugo)。

官方文档：[Documentation](https://gohugo.io/documentation/)。

完整客户端说明：[客户端安装指南](../../installers/client-install.md)。

## English

Purpose: Create, review, and troubleshoot Hugo documentation or content sites, including front matter, templates, taxonomies, modules, multilingual routes, and builds.

Clients: copy one folder for Codex or Claude Code using the commands below. For Cursor, Gemini CLI, Cline/Roo Code, Continue, Windsurf, and Aider, load `SKILL.md` through supported rules or read-only context. Native discovery was not tested in this audit.

Install example: run from the repository root with an absent destination (including symlinks); compare existing installations before updating. Copying a skill does not install its underlying tool.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/hugo-documentation-site" && test ! -L "$HOME/.codex/skills/hugo-documentation-site" && cp -R skills/docs-knowledge/hugo-documentation-site "$HOME/.codex/skills/hugo-documentation-site"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/hugo-documentation-site" && test ! -L "$HOME/.claude/skills/hugo-documentation-site" && cp -R skills/docs-knowledge/hugo-documentation-site "$HOME/.claude/skills/hugo-documentation-site"
```

Source evidence: [gohugoio/hugo](https://github.com/gohugoio/hugo), with 90603 stars at 2026-11-30T09:35:20.232855+00:00; live evidence is available from the [GitHub API](https://api.github.com/repos/gohugoio/hugo).

Official documentation: [Documentation](https://gohugo.io/documentation/).

Full client guidance: [Client Install Guide](../../installers/client-install.md).
