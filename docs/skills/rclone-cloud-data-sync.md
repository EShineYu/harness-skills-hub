# rclone-cloud-data-sync

## 中文

用途：设计、审查、调试和运维 rclone 文件传输、同步、挂载、过滤、加密与云存储自动化。

推荐客户端：Codex、Claude Code、Cursor、Gemini CLI、Windsurf、Continue、Cline、Roo Code、Aider。

安装示例：从仓库根目录执行。仅当目标既不是已有路径也不是符号链接时复制；已有安装保持原样，更新时先比较内容。

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
if [ ! -e "$HOME/.codex/skills/rclone-cloud-data-sync" ] && [ ! -L "$HOME/.codex/skills/rclone-cloud-data-sync" ]; then
  cp -R skills/devops-cloud-sre/rclone-cloud-data-sync "$HOME/.codex/skills/rclone-cloud-data-sync"
fi
if [ ! -e "$HOME/.claude/skills/rclone-cloud-data-sync" ] && [ ! -L "$HOME/.claude/skills/rclone-cloud-data-sync" ]; then
  cp -R skills/devops-cloud-sre/rclone-cloud-data-sync "$HOME/.claude/skills/rclone-cloud-data-sync"
fi
```

来源证据：[`rclone/rclone`](https://github.com/rclone/rclone)，检查时 stars 为 `61455`，时间 `2026-12-02T09:29:34.997379+00:00`；实时证据见 [GitHub API](https://api.github.com/repos/rclone/rclone)。

官方文档：[rclone documentation](https://rclone.org/docs/)。

客户端边界：Codex、Claude Code 提供单目录复制示例；其他客户端按[客户端安装说明](../../installers/client-install.md)加载所选 `SKILL.md`。本次仅验证隔离目录复制，未验证客户端原生发现或实际备份、同步、集群运行。复制前确认目标目录不存在，避免重复嵌套或覆盖。

## English

Purpose: design, review, debug, and operate rclone transfers, syncs, mounts, filters, encryption, and cloud-storage automation.

Recommended clients: Codex, Claude Code, Cursor, Gemini CLI, Windsurf, Continue, Cline, Roo Code, and Aider.

Install example: Run from the repository root. Copy only when the destination is neither an existing path nor a symlink; existing installations are preserved, so compare contents before updating.

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
if [ ! -e "$HOME/.codex/skills/rclone-cloud-data-sync" ] && [ ! -L "$HOME/.codex/skills/rclone-cloud-data-sync" ]; then
  cp -R skills/devops-cloud-sre/rclone-cloud-data-sync "$HOME/.codex/skills/rclone-cloud-data-sync"
fi
if [ ! -e "$HOME/.claude/skills/rclone-cloud-data-sync" ] && [ ! -L "$HOME/.claude/skills/rclone-cloud-data-sync" ]; then
  cp -R skills/devops-cloud-sre/rclone-cloud-data-sync "$HOME/.claude/skills/rclone-cloud-data-sync"
fi
```

Source evidence: [`rclone/rclone`](https://github.com/rclone/rclone), with `61455` stars at `2026-12-02T09:29:34.997379+00:00`; live evidence is available from the [GitHub API](https://api.github.com/repos/rclone/rclone).

Official documentation: [rclone documentation](https://rclone.org/docs/).

Client scope: Codex and Claude Code have single-folder copy examples; other clients load the selected `SKILL.md` using the [client install guide](../../installers/client-install.md). This run validates isolated folder copies only, not native client discovery or actual backup, sync, or cluster operation. Ensure the destination does not exist before copying to avoid nesting or overwriting an existing installation.
