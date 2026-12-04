# airflow-dag-pipeline-review

## 中文

用途：用于审查 Apache Airflow DAGs、task idempotency、schedules、sensors、retries、backfills、datasets、XCom usage 和数据管道运维。

Codex、Claude Code 可复制单个目录；其他客户端按[客户端安装说明](../../installers/client-install.md)加载规则或只读上下文，不表示已验证原生 skills 发现。

从仓库根目录执行；目标目录必须不存在（包括悬空符号链接）。更新已有安装前先检查并合并自己的修改。

安装示例：

Codex:

```bash
mkdir -p ~/.codex/skills
if [ ! -e "$HOME/.codex/skills/airflow-dag-pipeline-review" ] && [ ! -L "$HOME/.codex/skills/airflow-dag-pipeline-review" ]; then
  cp -R skills/data-ai-ml/airflow-dag-pipeline-review "$HOME/.codex/skills/airflow-dag-pipeline-review"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

Claude Code:

```bash
mkdir -p ~/.claude/skills
if [ ! -e "$HOME/.claude/skills/airflow-dag-pipeline-review" ] && [ ! -L "$HOME/.claude/skills/airflow-dag-pipeline-review" ]; then
  cp -R skills/data-ai-ml/airflow-dag-pipeline-review "$HOME/.claude/skills/airflow-dag-pipeline-review"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

来源证据：[`apache/airflow`](https://github.com/apache/airflow)，检查时 stars 为 `47839`，时间 `2026-12-04T09:27:37.388416+00:00`；[GitHub API](https://api.github.com/repos/apache/airflow)。

官方文档：[Documentation](https://airflow.apache.org/docs/)。

## English

Purpose: review Apache Airflow DAGs, task idempotency, schedules, sensors, retries, backfills, datasets, XCom usage, and data-pipeline operations.

Codex and Claude Code use a single copied folder. Other clients follow the [client installation guide](../../installers/client-install.md) for rules or read-only context; native skill discovery is not verified.

Run from the repository root; the destination must be absent, including dangling symlinks. Inspect and merge personal changes before updating an existing installation.

Install examples:

Codex:

```bash
mkdir -p ~/.codex/skills
if [ ! -e "$HOME/.codex/skills/airflow-dag-pipeline-review" ] && [ ! -L "$HOME/.codex/skills/airflow-dag-pipeline-review" ]; then
  cp -R skills/data-ai-ml/airflow-dag-pipeline-review "$HOME/.codex/skills/airflow-dag-pipeline-review"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

Claude Code:

```bash
mkdir -p ~/.claude/skills
if [ ! -e "$HOME/.claude/skills/airflow-dag-pipeline-review" ] && [ ! -L "$HOME/.claude/skills/airflow-dag-pipeline-review" ]; then
  cp -R skills/data-ai-ml/airflow-dag-pipeline-review "$HOME/.claude/skills/airflow-dag-pipeline-review"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

Source evidence: [`apache/airflow`](https://github.com/apache/airflow), `47839` stars at `2026-12-04T09:27:37.388416+00:00`; [GitHub API](https://api.github.com/repos/apache/airflow).

Official documentation: [Documentation](https://airflow.apache.org/docs/).
