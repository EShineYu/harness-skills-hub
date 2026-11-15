# terraform-infrastructure-review

## 中文

用途：用于审查 Terraform 模块、plan、provider、state 相关改动和基础设施 PR，重点关注破坏性替换、权限、公开暴露、加密、漂移和回滚风险。

客户端：Codex、Claude Code 可复制单个目录；其他客户端按其规则/上下文机制加载，未验证原生发现。详见[客户端安装说明](../../installers/client-install.md)。

安装示例：

```bash
cp -R skills/devops-cloud-sre/terraform-infrastructure-review ~/.codex/skills/terraform-infrastructure-review
```

来源证据：`hashicorp/terraform`，检查时 stars 为 `50238`，时间 `2026-11-15T09:29:10.049786+00:00`。

## English

Purpose: review Terraform modules, plans, providers, state-related changes, and infrastructure pull requests with focus on destructive replacement, permissions, exposure, encryption, drift, and rollback risk.

Clients: copy one directory for Codex or Claude Code; use rules/context loading for other clients. Native discovery is unverified. See the [client install guide](../../installers/client-install.md).

Install example:

```bash
cp -R skills/devops-cloud-sre/terraform-infrastructure-review ~/.codex/skills/terraform-infrastructure-review
```

Source evidence: `hashicorp/terraform`, `50238` stars at `2026-11-15T09:29:10.049786+00:00`.

来源 / Source: https://github.com/hashicorp/terraform

星标证据 / Star evidence: https://api.github.com/repos/hashicorp/terraform
