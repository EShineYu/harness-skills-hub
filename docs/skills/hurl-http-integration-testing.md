# hurl-http-integration-testing

## 中文

用途：使用 Hurl 编写、审查和排查确定性的 HTTP 集成、契约与端到端测试。

本仓库维护的适配版，非上游发布的官方 skill。对应工具需单独安装，复制 skill 不会安装工具。

从仓库根目录执行，按需选择目标客户端。命令会创建父目录；目标已存在（包括悬空符号链接）时停止复制。更新已有安装前先比较内容。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/hurl-http-integration-testing" && test ! -L "$HOME/.codex/skills/hurl-http-integration-testing" && cp -R skills/testing-qa/hurl-http-integration-testing "$HOME/.codex/skills/hurl-http-integration-testing"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/hurl-http-integration-testing" && test ! -L "$HOME/.claude/skills/hurl-http-integration-testing" && cp -R skills/testing-qa/hurl-http-integration-testing "$HOME/.claude/skills/hurl-http-integration-testing"
```

Codex、Claude Code 提供单目录复制路径；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf、Aider 使用[客户端安装指南](../../installers/client-install.md)中的规则或只读上下文方式。原生发现和实际工具执行未验证。

来源证据：[Orange-OpenSource/hurl](https://github.com/Orange-OpenSource/hurl)，19429 stars，检查时间 2026-12-03T09:27:51.260174+00:00；[GitHub API](https://api.github.com/repos/Orange-OpenSource/hurl)。来源未归档且非 fork。

官方文档：[使用指南](https://hurl.dev/docs/)。本轮范围与结果见[来源与验收报告](../curation-2026-12-03.md)。

## English

Purpose: Write, review, and debug deterministic HTTP integration, contract, and end-to-end tests with Hurl.

This is a hub-maintained adapter, not an upstream-published official skill. Install the underlying tool separately; copying the skill does not install it.

Run from the repository root and choose the client you need. Commands create the parent directory and stop copying when the destination exists, including dangling symlinks. Compare existing installations before updating.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/hurl-http-integration-testing" && test ! -L "$HOME/.codex/skills/hurl-http-integration-testing" && cp -R skills/testing-qa/hurl-http-integration-testing "$HOME/.codex/skills/hurl-http-integration-testing"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/hurl-http-integration-testing" && test ! -L "$HOME/.claude/skills/hurl-http-integration-testing" && cp -R skills/testing-qa/hurl-http-integration-testing "$HOME/.claude/skills/hurl-http-integration-testing"
```

Codex and Claude Code have single-folder copy paths. Cursor, Gemini CLI, Cline/Roo Code, Continue, Windsurf, and Aider use supported rules or read-only context through the [client install guide](../../installers/client-install.md). Native discovery and actual tool execution have not been verified.

Source evidence: [Orange-OpenSource/hurl](https://github.com/Orange-OpenSource/hurl), 19429 stars at 2026-12-03T09:27:51.260174+00:00; [GitHub API](https://api.github.com/repos/Orange-OpenSource/hurl). The source is unarchived and not a fork.

Official documentation: [usage guide](https://hurl.dev/docs/). See the [source and validation report](../curation-2026-12-03.md) for this run's scope and results.
