# mkdocs-documentation-site

## 中文

用途：创建、审查或排查 MkDocs 文档站点，覆盖 `mkdocs.yml` navigation、Markdown 页面、Material theme、plugins、search、links、diagrams 和部署。

选择边界：MkDocs 通用站点任务选择 mkdocs-documentation-site；已有站点维护选择 mkdocs-documentation-site-maintenance。按任务选择一个，避免重复载入。

安装：先确认目标目录不存在，再从仓库根目录执行所需客户端对应的复制命令；已有安装请先比较文件，避免嵌套复制或覆盖自定义内容。

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/docs-knowledge/mkdocs-documentation-site "$HOME/.codex/skills/mkdocs-documentation-site"
cp -R skills/docs-knowledge/mkdocs-documentation-site "$HOME/.claude/skills/mkdocs-documentation-site"
```

Codex / Claude Code 使用上述单目录安装；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf 按各客户端支持的规则或上下文方式引用所选 `SKILL.md`，Aider 可用 `/read`。这不代表已核验这些客户端的原生 skills 自动发现。详见 [客户端安装说明](../../installers/client-install.md)。

来源：[上游仓库](https://github.com/mkdocs/mkdocs)；[GitHub API 证据](https://api.github.com/repos/mkdocs/mkdocs)。`mkdocs/mkdocs` 在 `2026-11-12T09:31:57.694857+00:00` 检查为 **22544 stars**，未归档。本仓库维护精选适配版，并非上游官方 skill。

## English

Purpose: use this skill to create, review, or debug MkDocs documentation sites, including `mkdocs.yml` navigation, Markdown pages, Material theme settings, plugins, search, links, diagrams, and deployment.

Selection: Choose mkdocs-documentation-site for general site work or mkdocs-documentation-site-maintenance for existing-site maintenance; load one for the task.

Install: first confirm the destination does not exist, then run the copy command for your chosen client from the repository root. Compare existing installations before updating to avoid nested copies or overwriting custom content.

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/docs-knowledge/mkdocs-documentation-site "$HOME/.codex/skills/mkdocs-documentation-site"
cp -R skills/docs-knowledge/mkdocs-documentation-site "$HOME/.claude/skills/mkdocs-documentation-site"
```

Codex / Claude Code use the single-folder installation above. Reference the selected `SKILL.md` through supported rules or context in Cursor, Gemini CLI, Cline/Roo Code, Continue, and Windsurf; Aider can use `/read`. Native skill discovery in these clients has not been verified. See the [client installation guide](../../installers/client-install.md).

Source: [upstream repository](https://github.com/mkdocs/mkdocs); [GitHub API evidence](https://api.github.com/repos/mkdocs/mkdocs). `mkdocs/mkdocs` had **22544 stars** at `2026-11-12T09:31:57.694857+00:00` and was not archived. This hub maintains a curated adapter, not an upstream official skill.
