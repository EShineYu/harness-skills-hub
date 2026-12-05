# vitepress-documentation-site

## 中文

用途：用于编写、重构或审查 VitePress 文档站点、导航、Markdown 页面、Vue 增强内容、主题、构建与部署配置。

选择边界：按站点实际使用的框架选择本技能，避免同时安装多个同类站点技能。

安装：先确认目标目录不存在（含悬空链接），再从仓库根目录执行所需客户端对应的复制命令；已有安装请先比较文件，避免嵌套复制或覆盖自定义内容。复制 skill 不会安装站点工具。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/vitepress-documentation-site" && test ! -L "$HOME/.codex/skills/vitepress-documentation-site" && cp -R skills/docs-knowledge/vitepress-documentation-site "$HOME/.codex/skills/vitepress-documentation-site"
```

```bash
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/vitepress-documentation-site" && test ! -L "$HOME/.claude/skills/vitepress-documentation-site" && cp -R skills/docs-knowledge/vitepress-documentation-site "$HOME/.claude/skills/vitepress-documentation-site"
```

Codex / Claude Code 使用上述单目录安装；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf 按各客户端支持的规则或上下文方式引用所选 `SKILL.md`，Aider 可用 `/read`。这不代表已核验这些客户端的原生 skills 自动发现。详见 [客户端安装说明](../../installers/client-install.md)。

来源：[上游仓库](https://github.com/vuejs/vitepress)；[GitHub API 证据](https://api.github.com/repos/vuejs/vitepress)。`vuejs/vitepress` 在 `2026-12-05T09:34:03.497805+00:00` 检查为 **18545 stars**，未归档。本仓库维护精选适配版，并非上游官方 skill。

官方文档：[VitePress Guide](https://vitepress.dev/guide/what-is-vitepress)。

## English

Purpose: use this skill to author, restructure, or review VitePress documentation sites, navigation, Markdown pages, Vue-enhanced content, themes, builds, and deployment configuration.

Selection: Select this skill when the site uses this framework; avoid loading several equivalent site skills.

Install: first confirm the destination does not exist, including dangling symlinks, then run the copy command for your chosen client from the repository root. Compare existing installations before updating to avoid nested copies or overwriting custom content. Copying a skill does not install site tooling.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/vitepress-documentation-site" && test ! -L "$HOME/.codex/skills/vitepress-documentation-site" && cp -R skills/docs-knowledge/vitepress-documentation-site "$HOME/.codex/skills/vitepress-documentation-site"
```

```bash
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/vitepress-documentation-site" && test ! -L "$HOME/.claude/skills/vitepress-documentation-site" && cp -R skills/docs-knowledge/vitepress-documentation-site "$HOME/.claude/skills/vitepress-documentation-site"
```

Codex / Claude Code use the single-folder installation above. Reference the selected `SKILL.md` through supported rules or context in Cursor, Gemini CLI, Cline/Roo Code, Continue, and Windsurf; Aider can use `/read`. Native skill discovery in these clients has not been verified. See the [client installation guide](../../installers/client-install.md).

Source: [upstream repository](https://github.com/vuejs/vitepress); [GitHub API evidence](https://api.github.com/repos/vuejs/vitepress). `vuejs/vitepress` had **18545 stars** at `2026-12-05T09:34:03.497805+00:00` and was not archived. This hub maintains a curated adapter, not an upstream official skill.

Official documentation: [VitePress Guide](https://vitepress.dev/guide/what-is-vitepress).
