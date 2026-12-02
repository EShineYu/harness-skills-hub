# uptime-kuma-service-monitoring

## 中文

用途：规划、审查或排查 Uptime Kuma 的服务探测、状态页与告警通知，确保可用性信号和真实用户体验相符。

推荐客户端：Codex、Claude Code、Cursor、Gemini CLI、Windsurf、Continue、Cline、Roo Code、Aider。

安装示例：从仓库根目录执行。仅当目标既不是已有路径也不是符号链接时复制；已有安装保持原样，更新时先比较内容。

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
if [ ! -e "$HOME/.codex/skills/uptime-kuma-service-monitoring" ] && [ ! -L "$HOME/.codex/skills/uptime-kuma-service-monitoring" ]; then
  cp -R skills/devops-cloud-sre/uptime-kuma-service-monitoring "$HOME/.codex/skills/uptime-kuma-service-monitoring"
fi
if [ ! -e "$HOME/.claude/skills/uptime-kuma-service-monitoring" ] && [ ! -L "$HOME/.claude/skills/uptime-kuma-service-monitoring" ]; then
  cp -R skills/devops-cloud-sre/uptime-kuma-service-monitoring "$HOME/.claude/skills/uptime-kuma-service-monitoring"
fi
```

来源证据：[louislam/uptime-kuma](https://github.com/louislam/uptime-kuma)，检查时 stars 为 95115，时间 2026-12-02T09:29:36.276160+00:00；实时证据见 [GitHub API](https://api.github.com/repos/louislam/uptime-kuma)。

官方站点：[Uptime Kuma](https://uptime.kuma.pet/)。

客户端边界：Codex、Claude Code 提供单目录复制示例；其他客户端按[客户端安装说明](../../installers/client-install.md)加载所选 `SKILL.md`。本轮验证隔离复制，未验证客户端原生发现或真实监控告警。

## English

Purpose: plan, review, or troubleshoot Uptime Kuma service probes, status pages, and notifications so availability signals match real user experience.

Recommended clients: Codex, Claude Code, Cursor, Gemini CLI, Windsurf, Continue, Cline, Roo Code, and Aider.

Install example: Run from the repository root. Copy only when the destination is neither an existing path nor a symlink; existing installations are preserved, so compare contents before updating.

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
if [ ! -e "$HOME/.codex/skills/uptime-kuma-service-monitoring" ] && [ ! -L "$HOME/.codex/skills/uptime-kuma-service-monitoring" ]; then
  cp -R skills/devops-cloud-sre/uptime-kuma-service-monitoring "$HOME/.codex/skills/uptime-kuma-service-monitoring"
fi
if [ ! -e "$HOME/.claude/skills/uptime-kuma-service-monitoring" ] && [ ! -L "$HOME/.claude/skills/uptime-kuma-service-monitoring" ]; then
  cp -R skills/devops-cloud-sre/uptime-kuma-service-monitoring "$HOME/.claude/skills/uptime-kuma-service-monitoring"
fi
```

Source evidence: [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma), with 95115 stars at 2026-12-02T09:29:36.276160+00:00; live evidence is available from the [GitHub API](https://api.github.com/repos/louislam/uptime-kuma).

Official site: [Uptime Kuma](https://uptime.kuma.pet/).

Client scope: Codex and Claude Code have single-folder copy examples; other clients load the selected `SKILL.md` using the [client install guide](../../installers/client-install.md). This run validates isolated copies, not native client discovery or live monitoring and alerts.
