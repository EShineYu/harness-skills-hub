# k6-performance-testing

## 中文

用途：设计、审查或排查 k6 性能测试，覆盖工作负载、scenarios、checks、thresholds 和性能基线。

安装：在仓库根目录执行下列命令，按需保留目标客户端对应的复制命令。目标同名目录须不存在；已有安装先比较内容并单独决定如何同步，避免目录嵌套。

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/testing-qa/k6-performance-testing "$HOME/.codex/skills/k6-performance-testing"
cp -R skills/testing-qa/k6-performance-testing "$HOME/.claude/skills/k6-performance-testing"
```

Codex 和 Claude Code 提供单目录复制路径；其他客户端按[客户端安装说明](../../installers/client-install.md)加载受支持的规则或只读上下文，是否原生发现须以实际客户端为准。本轮验证目录复制，未验证客户端发现或真实测试运行。

来源证据：[grafana/k6](https://github.com/grafana/k6)，`32382` stars，检查时间 `2026-11-23T09:33:05.248518+00:00`；[GitHub API](https://api.github.com/repos/grafana/k6)。来源未归档且非 fork；star 数仅用于收录门槛。

官方文档：[使用指南](https://grafana.com/docs/k6/latest/)。

## English

Purpose: Design, review, or troubleshoot k6 performance tests, covering workloads, scenarios, checks, thresholds, and baselines.

Install from the repository root and keep the copy command for the client you need. The destination skill directory must not exist. Compare an existing installation and decide how to synchronize it separately to avoid nested folders.

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/testing-qa/k6-performance-testing "$HOME/.codex/skills/k6-performance-testing"
cp -R skills/testing-qa/k6-performance-testing "$HOME/.claude/skills/k6-performance-testing"
```

Codex and Claude Code have single-folder copy paths. For other clients, use supported rules or read-only context as described in the [client install guide](../../installers/client-install.md); native discovery depends on the actual client. This audit verifies folder copies, not native discovery or real test execution.

Source evidence: [grafana/k6](https://github.com/grafana/k6), `32382` stars checked at `2026-11-23T09:33:05.248518+00:00`; [GitHub API](https://api.github.com/repos/grafana/k6). The source is unarchived and not a fork; stars establish inclusion eligibility only.

Official documentation: [usage guide](https://grafana.com/docs/k6/latest/).
