# etcd-distributed-key-value-operations

## 中文

用途：设计、审查、调试和运维 etcd 集群、租约、watch、压缩、认证、备份与恢复。

推荐客户端：Codex、Claude Code、Cursor、Gemini CLI、Windsurf、Continue、Cline、Roo Code、Aider。

安装示例：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/devops-cloud-sre/etcd-distributed-key-value-operations ~/.codex/skills/etcd-distributed-key-value-operations
cp -R skills/devops-cloud-sre/etcd-distributed-key-value-operations ~/.claude/skills/etcd-distributed-key-value-operations
```

来源证据：[`etcd-io/etcd`](https://github.com/etcd-io/etcd)，检查时 stars 为 `52644`，时间 `2026-11-21T09:36:07.286559+00:00`；实时证据见 [GitHub API](https://api.github.com/repos/etcd-io/etcd)。

官方文档：[etcd documentation](https://etcd.io/docs/)。

客户端边界：Codex、Claude Code 提供单目录复制示例；其他客户端按[客户端安装说明](../../installers/client-install.md)加载所选 `SKILL.md`。本次仅验证隔离目录复制，未验证客户端原生发现或实际备份、同步、集群运行。复制前确认目标目录不存在，避免重复嵌套或覆盖。

## English

Purpose: design, review, debug, and operate etcd clusters, leases, watches, compaction, authentication, backup, and restore.

Recommended clients: Codex, Claude Code, Cursor, Gemini CLI, Windsurf, Continue, Cline, Roo Code, and Aider.

Install example:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/devops-cloud-sre/etcd-distributed-key-value-operations ~/.codex/skills/etcd-distributed-key-value-operations
cp -R skills/devops-cloud-sre/etcd-distributed-key-value-operations ~/.claude/skills/etcd-distributed-key-value-operations
```

Source evidence: [`etcd-io/etcd`](https://github.com/etcd-io/etcd), with `52644` stars at `2026-11-21T09:36:07.286559+00:00`; live evidence is available from the [GitHub API](https://api.github.com/repos/etcd-io/etcd).

Official documentation: [etcd documentation](https://etcd.io/docs/).

Client scope: Codex and Claude Code have single-folder copy examples; other clients load the selected `SKILL.md` using the [client install guide](../../installers/client-install.md). This run validates isolated folder copies only, not native client discovery or actual backup, sync, or cluster operation. Ensure the destination does not exist before copying to avoid nesting or overwriting an existing installation.
