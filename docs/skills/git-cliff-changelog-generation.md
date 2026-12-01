# git-cliff-changelog-generation

## 中文

用途：从 Git 历史生成和复查变更日志，核对标签范围、提交筛选及 cliff.toml 模板；不承担版本升级、打标签或发布。

本仓库维护的适配版，非上游发布的官方 skill。先安装对应工具；复制 skill 不会安装工具。

客户端：Codex、Claude Code 复制单个目录；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf、Aider 按客户端支持的规则或只读上下文加载 `SKILL.md`。客户端原生发现未验证。

安装：从仓库根目录执行，目标必须不存在（包括符号链接）；更新已有安装前先比较内容。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/git-cliff-changelog-generation" && test ! -L "$HOME/.codex/skills/git-cliff-changelog-generation" && cp -R skills/productivity-automation/git-cliff-changelog-generation "$HOME/.codex/skills/git-cliff-changelog-generation"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/git-cliff-changelog-generation" && test ! -L "$HOME/.claude/skills/git-cliff-changelog-generation" && cp -R skills/productivity-automation/git-cliff-changelog-generation "$HOME/.claude/skills/git-cliff-changelog-generation"
```

来源证据：[orhun/git-cliff](https://github.com/orhun/git-cliff)，12443 stars，检查时间 2026-12-01T09:31:08.177933+00:00；[GitHub API](https://api.github.com/repos/orhun/git-cliff)。

官方文档：[Documentation](https://git-cliff.org/docs/usage/examples/)。完整说明：[客户端安装指南](../../installers/client-install.md)。本轮工具实测范围见[来源与验收报告](../curation-2026-12-01.md)。

## English

Purpose: Generate and review changelogs from Git history, checking tag boundaries, commit selection, and cliff.toml templates; version bumps, tagging, and publishing remain separate operations.

This is a hub-maintained adapter, not an upstream-published official skill. Install the underlying tool separately; copying the skill does not install it.

Clients: copy one folder for Codex or Claude Code. For Cursor, Gemini CLI, Cline/Roo Code, Continue, Windsurf, and Aider, load `SKILL.md` through supported rules or read-only context. Native client discovery has not been tested.

Install: run from the repository root with an absent destination, including symlinks. Compare existing installations before updating.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/git-cliff-changelog-generation" && test ! -L "$HOME/.codex/skills/git-cliff-changelog-generation" && cp -R skills/productivity-automation/git-cliff-changelog-generation "$HOME/.codex/skills/git-cliff-changelog-generation"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/git-cliff-changelog-generation" && test ! -L "$HOME/.claude/skills/git-cliff-changelog-generation" && cp -R skills/productivity-automation/git-cliff-changelog-generation "$HOME/.claude/skills/git-cliff-changelog-generation"
```

Source evidence: [orhun/git-cliff](https://github.com/orhun/git-cliff), 12443 stars at 2026-12-01T09:31:08.177933+00:00; [GitHub API](https://api.github.com/repos/orhun/git-cliff).

Official documentation: [Documentation](https://git-cliff.org/docs/usage/examples/). Full guidance: [Client Install Guide](../../installers/client-install.md). Tool-runtime acceptance scope is recorded in the [source and validation report](../curation-2026-12-01.md).
