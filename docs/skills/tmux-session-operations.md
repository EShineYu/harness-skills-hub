# tmux-session-operations

## 中文

用途：精确定位 tmux 会话和 pane，运行持续终端任务、读取输出并验证实际进程结果。

本仓库维护的工具工作流适配版，不代表上游官方技能或背书。Codex、Claude Code 可复制单个目录；其他客户端通过规则或只读上下文载入。未验证原生自动发现。详见[客户端安装说明](../../installers/client-install.md)。

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/productivity-automation/tmux-session-operations ~/.codex/skills/tmux-session-operations
# 或 / or
cp -R skills/productivity-automation/tmux-session-operations ~/.claude/skills/tmux-session-operations
```

使用示例：在独立 tmux socket 中运行一个诊断任务，读取输出和真实退出码，只清理本次创建的会话。

来源证据：[tmux/tmux](https://github.com/tmux/tmux)，stars `50571`，检查时间 `2026-11-20T09:27:26.576264+00:00`；[GitHub API](https://api.github.com/repos/tmux/tmux)。

官方参考：https://github.com/tmux/tmux/blob/master/tmux.1

## English

Purpose: Target tmux sessions and panes, run persistent terminal jobs, capture output and verify actual process results.

This repository maintains a tool-workflow adapter, not an upstream official skill or endorsement. Copy one directory for Codex or Claude Code; use rules/read-only context for other clients. Native discovery is unverified. See the [client install guide](../../installers/client-install.md).

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/productivity-automation/tmux-session-operations ~/.codex/skills/tmux-session-operations
# 或 / or
cp -R skills/productivity-automation/tmux-session-operations ~/.claude/skills/tmux-session-operations
```

Example request: Run a diagnostic job on an isolated tmux socket, capture output and the real exit code, and clean up only this run’s session.

Source evidence: [tmux/tmux](https://github.com/tmux/tmux), `50571` stars checked at `2026-11-20T09:27:26.576264+00:00`; [GitHub API](https://api.github.com/repos/tmux/tmux).

Official reference: https://github.com/tmux/tmux/blob/master/tmux.1
