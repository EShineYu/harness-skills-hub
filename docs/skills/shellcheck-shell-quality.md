# shellcheck-shell-quality

## 中文

用途：编写、审查或排查 POSIX shell 与 Bash 脚本，覆盖引用、可移植性、错误处理、安全性和可维护性。

在仓库根目录执行，按需保留目标客户端的复制命令。目标 skill 目录必须不存在；已有安装请先比较内容并单独决定同步方式，避免嵌套复制或覆盖。

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/testing-qa/shellcheck-shell-quality "$HOME/.codex/skills/shellcheck-shell-quality"
cp -R skills/testing-qa/shellcheck-shell-quality "$HOME/.claude/skills/shellcheck-shell-quality"
```

Codex 和 Claude Code 提供单目录复制路径；其他客户端按[客户端安装说明](../../installers/client-install.md)加载受支持的规则或只读上下文。未验证原生发现或真实工具执行，目录复制验收不能代替它们。

来源证据：[koalaman/shellcheck](https://github.com/koalaman/shellcheck)，`40397` stars，检查时间 `2026-11-28T09:35:37.852754+00:00`；[GitHub API](https://api.github.com/repos/koalaman/shellcheck)。来源未归档且非 fork，星标仅用于收录门槛。

官方文档：[使用指南](https://www.shellcheck.net/wiki/)。

## English

Purpose: Write, review, or debug POSIX shell and Bash scripts for quoting, portability, error handling, security, and maintainability.

Run from the repository root and keep the copy command for the client you need. Destination skill directories must be absent. Compare existing installations and decide how to synchronize them separately to avoid nested copies or overwriting.

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/testing-qa/shellcheck-shell-quality "$HOME/.codex/skills/shellcheck-shell-quality"
cp -R skills/testing-qa/shellcheck-shell-quality "$HOME/.claude/skills/shellcheck-shell-quality"
```

Codex and Claude Code have single-folder copy paths. Other clients can load supported rules or read-only context through the [client install guide](../../installers/client-install.md). Native discovery and actual tool execution are unverified; folder copies do not establish either.

Source evidence: [koalaman/shellcheck](https://github.com/koalaman/shellcheck), `40397` stars checked at `2026-11-28T09:35:37.852754+00:00`; [GitHub API](https://api.github.com/repos/koalaman/shellcheck). The source is unarchived and not a fork; stars establish inclusion eligibility only.

Official documentation: [usage guide](https://www.shellcheck.net/wiki/).
