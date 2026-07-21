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
| `eslint-javascript-quality` | `software-engineering-development` | 27499 | [中文/English](docs/skills/eslint-javascript-quality.md) |
| `fastapi-service-development` | `software-engineering-development` | 100351 | [中文/English](docs/skills/fastapi-service-development.md) |
| `github-ci-repair` | `software-engineering-development` | 23522 | [中文/English](docs/skills/github-ci-repair.md) |
| `nextjs-app-router-review` | `software-engineering-development` | 140820 | [中文/English](docs/skills/nextjs-app-router-review.md) |
| `ruff-python-quality` | `software-engineering-development` | 48509 | [中文/English](docs/skills/ruff-python-quality.md) |
| `systematic-debugging` | `software-engineering-development` | 252063 | [中文/English](docs/skills/systematic-debugging.md) |
| `test-driven-development` | `software-engineering-development` | 252063 | [中文/English](docs/skills/test-driven-development.md) |
| `playwright-e2e-verification` | `testing-qa` | 23522 | [中文/English](docs/skills/playwright-e2e-verification.md) |
| `pytest-test-suite-design` | `testing-qa` | 14325 | [中文/English](docs/skills/pytest-test-suite-design.md) |
| `vitest-unit-testing` | `testing-qa` | 16829 | [中文/English](docs/skills/vitest-unit-testing.md) |
| `webapp-testing` | `testing-qa` | 160211 | [中文/English](docs/skills/webapp-testing.md) |
| `docker-container-build-review` | `devops-cloud-sre` | 71895 | [中文/English](docs/skills/docker-container-build-review.md) |
| `kubernetes-deployment-review` | `devops-cloud-sre` | 123685 | [中文/English](docs/skills/kubernetes-deployment-review.md) |
| `mcp-builder` | `devops-cloud-sre` | 160211 | [中文/English](docs/skills/mcp-builder.md) |
| `terraform-plan-review` | `devops-cloud-sre` | 49254 | [中文/English](docs/skills/terraform-plan-review.md) |
| `pandas-dataframe-analysis` | `data-ai-ml` | 49168 | [中文/English](docs/skills/pandas-dataframe-analysis.md) |
| `rag-pipeline-evaluation` | `data-ai-ml` | 141503 | [中文/English](docs/skills/rag-pipeline-evaluation.md) |
| `security-threat-modeling` | `security` | 23522 | [中文/English](docs/skills/security-threat-modeling.md) |
| `supabase-rls-policy-review` | `security` | 106144 | [中文/English](docs/skills/supabase-rls-policy-review.md) |
| `codex-skill-creator` | `docs-knowledge` | 23522 | [中文/English](docs/skills/codex-skill-creator.md) |
| `docusaurus-docs-site-maintenance` | `docs-knowledge` | 65567 | [中文/English](docs/skills/docusaurus-docs-site-maintenance.md) |
| `storybook-component-workflow` | `product-design` | 90659 | [中文/English](docs/skills/storybook-component-workflow.md) |
| `tailwind-design-system-review` | `product-design` | 95910 | [中文/English](docs/skills/tailwind-design-system-review.md) |
| `n8n-workflow-automation` | `productivity-automation` | 196020 | [中文/English](docs/skills/n8n-workflow-automation.md) |
| `postgres-schema-migration-review` | `domain-specific` | 21433 | [中文/English](docs/skills/postgres-schema-migration-review.md) |
| `prisma-schema-workflow` | `domain-specific` | 47107 | [中文/English](docs/skills/prisma-schema-workflow.md) |

Latest star snapshot time: `2026-07-11T17:34:55+08:00`.

## 安装 / Install

按需安装单个 skill，优先复制单个目录，而不是整仓安装。

Install one skill at a time by copying only the selected skill directory.

See [installers/client-install.md](installers/client-install.md).

## Registry

机器可读索引在 [registry.json](registry.json)。

The machine-readable index lives in [registry.json](registry.json).
