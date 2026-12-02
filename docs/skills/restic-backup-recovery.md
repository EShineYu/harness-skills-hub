# restic-backup-recovery

## 中文

用途：设计、审查、测试或运维 Restic 仓库、备份策略、快照、保留规则、完整性校验和恢复流程。

适合安装到：Codex、Claude Code、Cursor、Gemini CLI、Windsurf、Continue、Cline、Roo Code、Aider。

安装示例：从仓库根目录执行。仅当目标既不是已有路径也不是符号链接时复制；已有安装保持原样，更新时先比较内容。

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
if [ ! -e "$HOME/.codex/skills/restic-backup-recovery" ] && [ ! -L "$HOME/.codex/skills/restic-backup-recovery" ]; then
  cp -R skills/devops-cloud-sre/restic-backup-recovery "$HOME/.codex/skills/restic-backup-recovery"
fi
if [ ! -e "$HOME/.claude/skills/restic-backup-recovery" ] && [ ! -L "$HOME/.claude/skills/restic-backup-recovery" ]; then
  cp -R skills/devops-cloud-sre/restic-backup-recovery "$HOME/.claude/skills/restic-backup-recovery"
fi
```

来源证据：[`restic/restic`](https://github.com/restic/restic)，检查时 stars 为 `37616`，时间 `2026-12-02T09:29:35.784320+00:00`；实时证据见 [GitHub API](https://api.github.com/repos/restic/restic)。

官方文档：[Restic documentation](https://restic.readthedocs.io/en/stable/)。

客户端边界：Codex、Claude Code 提供单目录复制示例；其他客户端按[客户端安装说明](../../installers/client-install.md)加载所选 `SKILL.md`。本次仅验证隔离目录复制，未验证客户端原生发现或实际备份、同步、集群运行。复制前确认目标目录不存在，避免重复嵌套或覆盖。

## English

Purpose: design, review, test, or operate Restic repositories, backup policies, snapshots, retention, integrity checks, and recovery procedures.

Recommended clients: Codex, Claude Code, Cursor, Gemini CLI, Windsurf, Continue, Cline, Roo Code, Aider.

Install example: Run from the repository root. Copy only when the destination is neither an existing path nor a symlink; existing installations are preserved, so compare contents before updating.

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
if [ ! -e "$HOME/.codex/skills/restic-backup-recovery" ] && [ ! -L "$HOME/.codex/skills/restic-backup-recovery" ]; then
  cp -R skills/devops-cloud-sre/restic-backup-recovery "$HOME/.codex/skills/restic-backup-recovery"
fi
if [ ! -e "$HOME/.claude/skills/restic-backup-recovery" ] && [ ! -L "$HOME/.claude/skills/restic-backup-recovery" ]; then
  cp -R skills/devops-cloud-sre/restic-backup-recovery "$HOME/.claude/skills/restic-backup-recovery"
fi
```

Source evidence: [`restic/restic`](https://github.com/restic/restic), with `37616` stars at `2026-12-02T09:29:35.784320+00:00`; see the [GitHub API](https://api.github.com/repos/restic/restic) for live evidence.

Official documentation: [Restic documentation](https://restic.readthedocs.io/en/stable/).

Client scope: Codex and Claude Code have single-folder copy examples; other clients load the selected `SKILL.md` using the [client install guide](../../installers/client-install.md). This run validates isolated folder copies only, not native client discovery or actual backup, sync, or cluster operation. Ensure the destination does not exist before copying to avoid nesting or overwriting an existing installation.
