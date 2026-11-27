# terraform-plan-review

## 中文

用途：编写、审查或排查 Terraform module、provider、state 变化、plan、变量、输出、workspace、drift、import 和基础设施发布风险。

客户端：Codex、Claude Code 可复制单个目录；其他客户端按其规则/上下文机制加载，未验证原生发现。详见[客户端安装说明](../../installers/client-install.md)。

安装示例（在仓库根目录执行；两个目标 skill 目录必须不存在，避免嵌套复制或覆盖已有安装）：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/devops-cloud-sre/terraform-plan-review ~/.codex/skills/terraform-plan-review
cp -R skills/devops-cloud-sre/terraform-plan-review ~/.claude/skills/terraform-plan-review
```

来源证据：`hashicorp/terraform`，检查时 stars 为 `50357`，时间 `2026-11-27T09:31:06.848760+00:00`。

## English

Purpose: use this skill to author, review, or debug Terraform modules, providers, state changes, plans, variables, outputs, workspaces, drift, imports, and infrastructure rollout risk.

Clients: copy one directory for Codex or Claude Code; use rules/context loading for other clients. Native discovery is unverified. See the [client install guide](../../installers/client-install.md).

Install example (run from the repository root; both destination skill directories must be absent to avoid nested copies or overwriting an existing installation):

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/devops-cloud-sre/terraform-plan-review ~/.codex/skills/terraform-plan-review
cp -R skills/devops-cloud-sre/terraform-plan-review ~/.claude/skills/terraform-plan-review
```

Source evidence: `hashicorp/terraform`, `50357` stars at `2026-11-27T09:31:06.848760+00:00`.

来源 / Source: https://github.com/hashicorp/terraform

星标证据 / Star evidence: https://api.github.com/repos/hashicorp/terraform
