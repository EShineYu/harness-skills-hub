# jujutsu-change-management

## 中文

用途：在已有 Jujutsu 仓库检查、组织本地变更与 bookmarks，并核对 Git 互操作边界。查询也可能记录工作副本快照；不会默认初始化 Git 仓库或发布远端。

本仓库维护的适配版，非上游发布的官方 skill。先安装对应工具；复制 skill 不会安装工具。

客户端：Codex、Claude Code 复制单个目录；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf、Aider 按客户端支持的规则或只读上下文加载 `SKILL.md`。客户端原生发现未验证。

安装：从仓库根目录执行，目标必须不存在（包括符号链接）；更新已有安装前先比较内容。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/jujutsu-change-management" && test ! -L "$HOME/.codex/skills/jujutsu-change-management" && cp -R skills/software-engineering-development/jujutsu-change-management "$HOME/.codex/skills/jujutsu-change-management"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/jujutsu-change-management" && test ! -L "$HOME/.claude/skills/jujutsu-change-management" && cp -R skills/software-engineering-development/jujutsu-change-management "$HOME/.claude/skills/jujutsu-change-management"
```

来源证据：[jj-vcs/jj](https://github.com/jj-vcs/jj)，32708 stars，检查时间 2026-12-01T09:31:08.270590+00:00；[GitHub API](https://api.github.com/repos/jj-vcs/jj)。

官方文档：[Documentation](https://docs.jj-vcs.dev/latest/tutorial/)。完整说明：[客户端安装指南](../../installers/client-install.md)。本轮工具实测范围见[来源与验收报告](../curation-2026-12-01.md)。

## English

Purpose: Inspect and organize changes and bookmarks in an existing Jujutsu repository, including Git interoperability. Inspection may snapshot the working copy; Git-only repositories are not initialized and remote changes are not published by default.

This is a hub-maintained adapter, not an upstream-published official skill. Install the underlying tool separately; copying the skill does not install it.

Clients: copy one folder for Codex or Claude Code. For Cursor, Gemini CLI, Cline/Roo Code, Continue, Windsurf, and Aider, load `SKILL.md` through supported rules or read-only context. Native client discovery has not been tested.

Install: run from the repository root with an absent destination, including symlinks. Compare existing installations before updating.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/jujutsu-change-management" && test ! -L "$HOME/.codex/skills/jujutsu-change-management" && cp -R skills/software-engineering-development/jujutsu-change-management "$HOME/.codex/skills/jujutsu-change-management"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/jujutsu-change-management" && test ! -L "$HOME/.claude/skills/jujutsu-change-management" && cp -R skills/software-engineering-development/jujutsu-change-management "$HOME/.claude/skills/jujutsu-change-management"
```

Source evidence: [jj-vcs/jj](https://github.com/jj-vcs/jj), 32708 stars at 2026-12-01T09:31:08.270590+00:00; [GitHub API](https://api.github.com/repos/jj-vcs/jj).

Official documentation: [Documentation](https://docs.jj-vcs.dev/latest/tutorial/). Full guidance: [Client Install Guide](../../installers/client-install.md). Tool-runtime acceptance scope is recorded in the [source and validation report](../curation-2026-12-01.md).
