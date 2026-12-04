# mlflow-experiment-lifecycle

## 中文

用途：用于设计、审查、排查或运维 MLflow 实验，覆盖 tracking、模型打包、model registry、评估、部署晋级和 artifacts 管理。

Codex、Claude Code 可复制单个目录；其他客户端按[客户端安装说明](../../installers/client-install.md)加载规则或只读上下文，不表示已验证原生 skills 发现。

从仓库根目录执行；目标目录必须不存在（包括悬空符号链接）。更新已有安装前先检查并合并自己的修改。

安装示例：

Codex:

```bash
mkdir -p ~/.codex/skills
if [ ! -e "$HOME/.codex/skills/mlflow-experiment-lifecycle" ] && [ ! -L "$HOME/.codex/skills/mlflow-experiment-lifecycle" ]; then
  cp -R skills/data-ai-ml/mlflow-experiment-lifecycle "$HOME/.codex/skills/mlflow-experiment-lifecycle"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

Claude Code:

```bash
mkdir -p ~/.claude/skills
if [ ! -e "$HOME/.claude/skills/mlflow-experiment-lifecycle" ] && [ ! -L "$HOME/.claude/skills/mlflow-experiment-lifecycle" ]; then
  cp -R skills/data-ai-ml/mlflow-experiment-lifecycle "$HOME/.claude/skills/mlflow-experiment-lifecycle"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

来源证据：[`mlflow/mlflow`](https://github.com/mlflow/mlflow)，检查时 stars 为 `29080`，时间 `2026-12-04T09:27:37.058055+00:00`；实时证据见 [GitHub API](https://api.github.com/repos/mlflow/mlflow)。

官方文档：[MLflow documentation](https://mlflow.org/docs/latest/)。

## English

Purpose: design, review, debug, or operate MLflow experiments, tracking, model packaging, model registry, evaluation, deployment promotion, and artifact management.

Codex and Claude Code use a single copied folder. Other clients follow the [client installation guide](../../installers/client-install.md) for rules or read-only context; native skill discovery is not verified.

Run from the repository root; the destination must be absent, including dangling symlinks. Inspect and merge personal changes before updating an existing installation.

Install examples:

Codex:

```bash
mkdir -p ~/.codex/skills
if [ ! -e "$HOME/.codex/skills/mlflow-experiment-lifecycle" ] && [ ! -L "$HOME/.codex/skills/mlflow-experiment-lifecycle" ]; then
  cp -R skills/data-ai-ml/mlflow-experiment-lifecycle "$HOME/.codex/skills/mlflow-experiment-lifecycle"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

Claude Code:

```bash
mkdir -p ~/.claude/skills
if [ ! -e "$HOME/.claude/skills/mlflow-experiment-lifecycle" ] && [ ! -L "$HOME/.claude/skills/mlflow-experiment-lifecycle" ]; then
  cp -R skills/data-ai-ml/mlflow-experiment-lifecycle "$HOME/.claude/skills/mlflow-experiment-lifecycle"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

Source evidence: [`mlflow/mlflow`](https://github.com/mlflow/mlflow), with `29080` stars at `2026-12-04T09:27:37.058055+00:00`; see the [GitHub API](https://api.github.com/repos/mlflow/mlflow) for live evidence.

Official documentation: [MLflow documentation](https://mlflow.org/docs/latest/).
