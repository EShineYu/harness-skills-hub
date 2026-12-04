# jupyter-notebook-reproducibility

## 中文

用途：审查、清理或调试 Jupyter Notebook，覆盖可复现分析、顺序执行、隐藏状态、依赖、输出、数据来源和转换为脚本。

Codex、Claude Code 可复制单个目录；其他客户端按[客户端安装说明](../../installers/client-install.md)加载规则或只读上下文，不表示已验证原生 skills 发现。

从仓库根目录执行；目标目录必须不存在（包括悬空符号链接）。更新已有安装前先检查并合并自己的修改。

安装示例：

Codex:

```bash
mkdir -p ~/.codex/skills
if [ ! -e "$HOME/.codex/skills/jupyter-notebook-reproducibility" ] && [ ! -L "$HOME/.codex/skills/jupyter-notebook-reproducibility" ]; then
  cp -R skills/data-ai-ml/jupyter-notebook-reproducibility "$HOME/.codex/skills/jupyter-notebook-reproducibility"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

Claude Code:

```bash
mkdir -p ~/.claude/skills
if [ ! -e "$HOME/.claude/skills/jupyter-notebook-reproducibility" ] && [ ! -L "$HOME/.claude/skills/jupyter-notebook-reproducibility" ]; then
  cp -R skills/data-ai-ml/jupyter-notebook-reproducibility "$HOME/.claude/skills/jupyter-notebook-reproducibility"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

来源证据：[`jupyter/notebook`](https://github.com/jupyter/notebook)，检查时 stars 为 `13497`，时间 `2026-12-04T09:27:36.983868+00:00`；[GitHub API](https://api.github.com/repos/jupyter/notebook)。

官方文档：[Documentation](https://jupyter-notebook.readthedocs.io/en/latest/)。

## English

Purpose: use this skill to review, clean, or debug Jupyter notebooks for reproducible analysis, ordered execution, hidden state, dependencies, outputs, data provenance, and conversion to scripts.

Codex and Claude Code use a single copied folder. Other clients follow the [client installation guide](../../installers/client-install.md) for rules or read-only context; native skill discovery is not verified.

Run from the repository root; the destination must be absent, including dangling symlinks. Inspect and merge personal changes before updating an existing installation.

Install examples:

Codex:

```bash
mkdir -p ~/.codex/skills
if [ ! -e "$HOME/.codex/skills/jupyter-notebook-reproducibility" ] && [ ! -L "$HOME/.codex/skills/jupyter-notebook-reproducibility" ]; then
  cp -R skills/data-ai-ml/jupyter-notebook-reproducibility "$HOME/.codex/skills/jupyter-notebook-reproducibility"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

Claude Code:

```bash
mkdir -p ~/.claude/skills
if [ ! -e "$HOME/.claude/skills/jupyter-notebook-reproducibility" ] && [ ! -L "$HOME/.claude/skills/jupyter-notebook-reproducibility" ]; then
  cp -R skills/data-ai-ml/jupyter-notebook-reproducibility "$HOME/.claude/skills/jupyter-notebook-reproducibility"
else
  echo "Destination already exists; inspect it before updating." >&2
  false
fi
```

Source evidence: [`jupyter/notebook`](https://github.com/jupyter/notebook), `13497` stars at `2026-12-04T09:27:36.983868+00:00`; [GitHub API](https://api.github.com/repos/jupyter/notebook).

Official documentation: [Documentation](https://jupyter-notebook.readthedocs.io/en/latest/).
