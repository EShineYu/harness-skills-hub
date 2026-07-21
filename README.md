# Harness Skills Hub

高质量、可审计、可按需安装的 AI agent skills 仓库。

High-quality, auditable, on-demand installable AI agent skills.

## 收录标准 / Inclusion Rules

- 正式收录来源必须在检查时达到 GitHub stars >= 10,000。
- Official entries must come from sources with GitHub stars >= 10,000 at check time.
- 每条记录必须保存 `source_url`、`evidence_url`、`stars`、`stars_checked_at`。
- Each entry must record `source_url`, `evidence_url`, `stars`, and `stars_checked_at`.
- Skill 本体保持精简，使用说明和安装说明使用中英双语。
- Skill bodies stay concise; usage and installation docs are bilingual.
- 不整段复制上游 skill。这里维护精选适配版，并保留来源证据。
- Upstream skills are not copied wholesale. This hub keeps curated adapters with source evidence.

## 分类 / Categories

| Category | 中文说明 | English |
| --- | --- | --- |
| `software-engineering-development` | 软件工程开发类 | Software engineering development |
| `testing-qa` | 测试与质量保障 | Testing and QA |
| `devops-cloud-sre` | DevOps、云与 SRE | DevOps, cloud, and SRE |
| `data-ai-ml` | 数据、AI 与机器学习 | Data, AI, and ML |
| `security` | 安全工程 | Security engineering |
| `docs-knowledge` | 文档与知识管理 | Documentation and knowledge |
| `product-design` | 产品与设计 | Product and design |
| `productivity-automation` | 效率与自动化 | Productivity and automation |
| `domain-specific` | 业务/领域专项 | Domain-specific workflows |

## Skills

| Skill | Category | Source stars | Usage |
| --- | --- | ---: | --- |
| `fastapi-service-development` | `software-engineering-development` | 100308 | [中文/English](docs/skills/fastapi-service-development.md) |
| `github-ci-repair` | `software-engineering-development` | 23475 | [中文/English](docs/skills/github-ci-repair.md) |
| `systematic-debugging` | `software-engineering-development` | 251334 | [中文/English](docs/skills/systematic-debugging.md) |
| `test-driven-development` | `software-engineering-development` | 251334 | [中文/English](docs/skills/test-driven-development.md) |
| `playwright-e2e-verification` | `testing-qa` | 23475 | [中文/English](docs/skills/playwright-e2e-verification.md) |
| `pytest-test-suite-design` | `testing-qa` | 14324 | [中文/English](docs/skills/pytest-test-suite-design.md) |
| `webapp-testing` | `testing-qa` | 159973 | [中文/English](docs/skills/webapp-testing.md) |
| `kubernetes-deployment-review` | `devops-cloud-sre` | 123670 | [中文/English](docs/skills/kubernetes-deployment-review.md) |
| `mcp-builder` | `devops-cloud-sre` | 159973 | [中文/English](docs/skills/mcp-builder.md) |
| `terraform-infrastructure-review` | `devops-cloud-sre` | 49042 | [中文/English](docs/skills/terraform-infrastructure-review.md) |
| `rag-pipeline-evaluation` | `data-ai-ml` | 141453 | [中文/English](docs/skills/rag-pipeline-evaluation.md) |
| `security-threat-modeling` | `security` | 23475 | [中文/English](docs/skills/security-threat-modeling.md) |
| `supabase-rls-policy-review` | `security` | 106086 | [中文/English](docs/skills/supabase-rls-policy-review.md) |
| `codex-skill-creator` | `docs-knowledge` | 23475 | [中文/English](docs/skills/codex-skill-creator.md) |
| `docusaurus-docs-site-maintenance` | `docs-knowledge` | 65555 | [中文/English](docs/skills/docusaurus-docs-site-maintenance.md) |
| `storybook-component-workflow` | `product-design` | 90645 | [中文/English](docs/skills/storybook-component-workflow.md) |
| `n8n-workflow-automation` | `productivity-automation` | 195914 | [中文/English](docs/skills/n8n-workflow-automation.md) |
| `postgres-schema-migration-review` | `domain-specific` | 21422 | [中文/English](docs/skills/postgres-schema-migration-review.md) |

Latest star snapshot time: `2026-07-10T17:32:35+08:00`.

## 安装 / Install

按需安装单个 skill，优先复制单个目录，而不是整仓安装。

Install one skill at a time by copying only the selected skill directory.

See [installers/client-install.md](installers/client-install.md).

## Registry

机器可读索引在 [registry.json](registry.json)。

The machine-readable index lives in [registry.json](registry.json).
