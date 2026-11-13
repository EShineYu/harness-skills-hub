# temporal-workflow-durability-review

## 中文

用途：审查 Temporal workflow 和 activity 的重试、确定性、版本演进、回放与恢复行为。

安装：先确认目标目录不存在，再从仓库根目录执行所需客户端的命令；更新已有安装前先比较文件，避免嵌套复制或覆盖自定义内容。

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/domain-specific/temporal-workflow-durability-review "$HOME/.codex/skills/temporal-workflow-durability-review"
cp -R skills/domain-specific/temporal-workflow-durability-review "$HOME/.claude/skills/temporal-workflow-durability-review"
```

Codex / Claude Code 使用单目录安装。Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf 按客户端支持的规则或上下文方式引用所选 `SKILL.md`；Aider 可用 `/read`。未核验这些客户端的原生 skills 自动发现。详见[客户端安装说明](../../installers/client-install.md)。

来源：[上游仓库](https://github.com/temporalio/temporal)；[GitHub API 证据](https://api.github.com/repos/temporalio/temporal)。在 `2026-11-13T09:35:45.648579+00:00` 检查为 **24375 stars**，未归档。本仓库维护精选适配版，并非上游官方 skill。

官方文档：[Temporal Documentation](https://docs.temporal.io/)（本轮未重新检查可达性）。

## English

Purpose: Review Temporal workflows and activities for retries, determinism, versioning, replay, and recovery.

Install: confirm the destination does not exist, then run the command for your chosen client from the repository root. Compare existing installations before updating to avoid nested copies or overwriting custom content.

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/domain-specific/temporal-workflow-durability-review "$HOME/.codex/skills/temporal-workflow-durability-review"
cp -R skills/domain-specific/temporal-workflow-durability-review "$HOME/.claude/skills/temporal-workflow-durability-review"
```

Codex / Claude Code use single-folder installation. Reference the selected `SKILL.md` through supported rules or context in Cursor, Gemini CLI, Cline/Roo Code, Continue, and Windsurf; Aider can use `/read`. Native skill discovery has not been verified. See the [client installation guide](../../installers/client-install.md).

Source: [upstream repository](https://github.com/temporalio/temporal); [GitHub API evidence](https://api.github.com/repos/temporalio/temporal). Checked at `2026-11-13T09:35:45.648579+00:00`: **24375 stars**, not archived. This hub maintains a curated adapter, not an upstream official skill.

Official documentation: [Temporal Documentation](https://docs.temporal.io/) (reachability was not rechecked in this run).
