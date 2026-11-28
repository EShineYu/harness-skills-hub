# hurl-http-integration-testing

## 中文

用途：使用 Hurl 编写、审查和排查确定性的 HTTP 集成、契约与端到端测试。

在仓库根目录执行，按需保留目标客户端的复制命令。目标 skill 目录必须不存在；已有安装请先比较内容并单独决定同步方式，避免嵌套复制或覆盖。

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/testing-qa/hurl-http-integration-testing "$HOME/.codex/skills/hurl-http-integration-testing"
cp -R skills/testing-qa/hurl-http-integration-testing "$HOME/.claude/skills/hurl-http-integration-testing"
```

Codex 和 Claude Code 提供单目录复制路径；其他客户端按[客户端安装说明](../../installers/client-install.md)加载受支持的规则或只读上下文。未验证原生发现或真实工具执行，目录复制验收不能代替它们。

来源证据：[Orange-OpenSource/hurl](https://github.com/Orange-OpenSource/hurl)，`19385` stars，检查时间 `2026-11-28T09:35:39.121115+00:00`；[GitHub API](https://api.github.com/repos/Orange-OpenSource/hurl)。来源未归档且非 fork，星标仅用于收录门槛。

官方文档：[使用指南](https://hurl.dev/docs/)。

## English

Purpose: Write, review, and debug deterministic HTTP integration, contract, and end-to-end tests with Hurl.

Run from the repository root and keep the copy command for the client you need. Destination skill directories must be absent. Compare existing installations and decide how to synchronize them separately to avoid nested copies or overwriting.

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/testing-qa/hurl-http-integration-testing "$HOME/.codex/skills/hurl-http-integration-testing"
cp -R skills/testing-qa/hurl-http-integration-testing "$HOME/.claude/skills/hurl-http-integration-testing"
```

Codex and Claude Code have single-folder copy paths. Other clients can load supported rules or read-only context through the [client install guide](../../installers/client-install.md). Native discovery and actual tool execution are unverified; folder copies do not establish either.

Source evidence: [Orange-OpenSource/hurl](https://github.com/Orange-OpenSource/hurl), `19385` stars checked at `2026-11-28T09:35:39.121115+00:00`; [GitHub API](https://api.github.com/repos/Orange-OpenSource/hurl). The source is unarchived and not a fork; stars establish inclusion eligibility only.

Official documentation: [usage guide](https://hurl.dev/docs/).
