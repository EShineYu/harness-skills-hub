# docusaurus-docs-site-maintenance

## 中文

用途：用于编写、重组或审查 Docusaurus 文档站点、sidebars、版本化文档、MDX 页面、构建、搜索、链接和内容导航。

选择边界：按站点实际使用的框架选择本技能，避免同时安装多个同类站点技能。

安装：先确认目标目录不存在，再从仓库根目录执行所需客户端对应的复制命令；已有安装请先比较文件，避免嵌套复制或覆盖自定义内容。

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/docs-knowledge/docusaurus-docs-site-maintenance "$HOME/.codex/skills/docusaurus-docs-site-maintenance"
cp -R skills/docs-knowledge/docusaurus-docs-site-maintenance "$HOME/.claude/skills/docusaurus-docs-site-maintenance"
```

Codex / Claude Code 使用上述单目录安装；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf 按各客户端支持的规则或上下文方式引用所选 `SKILL.md`，Aider 可用 `/read`。这不代表已核验这些客户端的原生 skills 自动发现。详见 [客户端安装说明](../../installers/client-install.md)。

来源：[上游仓库](https://github.com/meta/docusaurus)；[GitHub API 证据](https://api.github.com/repos/meta/docusaurus)。`meta/docusaurus` 在 `2026-11-12T09:31:58.588165+00:00` 检查为 **66716 stars**，未归档。本仓库维护精选适配版，并非上游官方 skill。

## English

Purpose: author, restructure, or review Docusaurus documentation sites, sidebars, versioning, MDX pages, docs builds, search, links, and content navigation.

Selection: Select this skill when the site uses this framework; avoid loading several equivalent site skills.

Install: first confirm the destination does not exist, then run the copy command for your chosen client from the repository root. Compare existing installations before updating to avoid nested copies or overwriting custom content.

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/docs-knowledge/docusaurus-docs-site-maintenance "$HOME/.codex/skills/docusaurus-docs-site-maintenance"
cp -R skills/docs-knowledge/docusaurus-docs-site-maintenance "$HOME/.claude/skills/docusaurus-docs-site-maintenance"
```

Codex / Claude Code use the single-folder installation above. Reference the selected `SKILL.md` through supported rules or context in Cursor, Gemini CLI, Cline/Roo Code, Continue, and Windsurf; Aider can use `/read`. Native skill discovery in these clients has not been verified. See the [client installation guide](../../installers/client-install.md).

Source: [upstream repository](https://github.com/meta/docusaurus); [GitHub API evidence](https://api.github.com/repos/meta/docusaurus). `meta/docusaurus` had **66716 stars** at `2026-11-12T09:31:58.588165+00:00` and was not archived. This hub maintains a curated adapter, not an upstream official skill.
