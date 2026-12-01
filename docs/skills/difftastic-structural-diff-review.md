# difftastic-structural-diff-review

## 中文

用途：用 Difftastic 比较语法变化与格式噪声，同时保留普通文本 diff；明确退出码、文本回退及冲突比较边界。

本仓库维护的适配版，非上游发布的官方 skill。先安装对应工具；复制 skill 不会安装工具。

客户端：Codex、Claude Code 复制单个目录；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf、Aider 按客户端支持的规则或只读上下文加载 `SKILL.md`。客户端原生发现未验证。

安装：从仓库根目录执行，目标必须不存在（包括符号链接）；更新已有安装前先比较内容。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/difftastic-structural-diff-review" && test ! -L "$HOME/.codex/skills/difftastic-structural-diff-review" && cp -R skills/software-engineering-development/difftastic-structural-diff-review "$HOME/.codex/skills/difftastic-structural-diff-review"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/difftastic-structural-diff-review" && test ! -L "$HOME/.claude/skills/difftastic-structural-diff-review" && cp -R skills/software-engineering-development/difftastic-structural-diff-review "$HOME/.claude/skills/difftastic-structural-diff-review"
```

来源证据：[Wilfred/difftastic](https://github.com/Wilfred/difftastic)，26304 stars，检查时间 2026-12-01T09:31:08.150008+00:00；[GitHub API](https://api.github.com/repos/Wilfred/difftastic)。

官方文档：[Documentation](https://difftastic.wilfred.me.uk/usage.html)。完整说明：[客户端安装指南](../../installers/client-install.md)。本轮工具实测范围见[来源与验收报告](../curation-2026-12-01.md)。

## English

Purpose: Compare syntax changes and formatting noise with Difftastic while retaining an ordinary text diff, with explicit exit-code, text-fallback, and conflict-comparison boundaries.

This is a hub-maintained adapter, not an upstream-published official skill. Install the underlying tool separately; copying the skill does not install it.

Clients: copy one folder for Codex or Claude Code. For Cursor, Gemini CLI, Cline/Roo Code, Continue, Windsurf, and Aider, load `SKILL.md` through supported rules or read-only context. Native client discovery has not been tested.

Install: run from the repository root with an absent destination, including symlinks. Compare existing installations before updating.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/difftastic-structural-diff-review" && test ! -L "$HOME/.codex/skills/difftastic-structural-diff-review" && cp -R skills/software-engineering-development/difftastic-structural-diff-review "$HOME/.codex/skills/difftastic-structural-diff-review"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/difftastic-structural-diff-review" && test ! -L "$HOME/.claude/skills/difftastic-structural-diff-review" && cp -R skills/software-engineering-development/difftastic-structural-diff-review "$HOME/.claude/skills/difftastic-structural-diff-review"
```

Source evidence: [Wilfred/difftastic](https://github.com/Wilfred/difftastic), 26304 stars at 2026-12-01T09:31:08.150008+00:00; [GitHub API](https://api.github.com/repos/Wilfred/difftastic).

Official documentation: [Documentation](https://difftastic.wilfred.me.uk/usage.html). Full guidance: [Client Install Guide](../../installers/client-install.md). Tool-runtime acceptance scope is recorded in the [source and validation report](../curation-2026-12-01.md).
