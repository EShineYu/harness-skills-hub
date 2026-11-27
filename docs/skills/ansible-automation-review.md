# ansible-automation-review

## 中文

用途：编写、审查或调试 Ansible playbook、role、inventory、collection、幂等性、handler、变量、template、部署自动化和 CI 检查。

客户端：Codex、Claude Code 可复制单个目录；其他客户端按其规则/上下文机制加载，未验证原生发现。详见[客户端安装说明](../../installers/client-install.md)。

安装示例（在仓库根目录执行；两个目标 skill 目录必须不存在，避免嵌套复制或覆盖已有安装）：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/productivity-automation/ansible-automation-review ~/.codex/skills/ansible-automation-review
cp -R skills/productivity-automation/ansible-automation-review ~/.claude/skills/ansible-automation-review
```

来源证据：`ansible/ansible`，检查时 stars 为 `71666`，时间 `2026-11-27T09:31:06.939926+00:00`。

## English

Purpose: use this skill to write, review, or debug Ansible playbooks, roles, inventories, collections, idempotency, handlers, variables, templates, deployment automation, and CI checks.

Clients: copy one directory for Codex or Claude Code; use rules/context loading for other clients. Native discovery is unverified. See the [client install guide](../../installers/client-install.md).

Install example (run from the repository root; both destination skill directories must be absent to avoid nested copies or overwriting an existing installation):

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/productivity-automation/ansible-automation-review ~/.codex/skills/ansible-automation-review
cp -R skills/productivity-automation/ansible-automation-review ~/.claude/skills/ansible-automation-review
```

Source evidence: `ansible/ansible`, `71666` stars at `2026-11-27T09:31:06.939926+00:00`.

来源 / Source: https://github.com/ansible/ansible

星标证据 / Star evidence: https://api.github.com/repos/ansible/ansible
