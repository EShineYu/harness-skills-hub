# fzf-selection-workflows

## 中文

用途：构建交互式模糊选择或无终端过滤管道，保留文件名边界并控制预览和执行绑定。

本仓库维护的工具工作流适配版，不代表上游官方技能或背书。Codex、Claude Code 可复制单个目录；其他客户端通过规则或只读上下文载入。未验证原生自动发现。详见[客户端安装说明](../../installers/client-install.md)。

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/productivity-automation/fzf-selection-workflows ~/.codex/skills/fzf-selection-workflows
# 或 / or
cp -R skills/productivity-automation/fzf-selection-workflows ~/.claude/skills/fzf-selection-workflows
```

使用示例：给项目文件选择器接入 fzf，支持空结果和取消；文件名有空格或换行时也不能误执行。

来源证据：[junegunn/fzf](https://github.com/junegunn/fzf)，stars `84303`，检查时间 `2026-11-20T09:27:26.409305+00:00`；[GitHub API](https://api.github.com/repos/junegunn/fzf)。

官方参考：https://github.com/junegunn/fzf/blob/master/README.md

## English

Purpose: Build interactive fuzzy selection or noninteractive filtering pipelines while preserving filenames and controlling previews/bindings.

This repository maintains a tool-workflow adapter, not an upstream official skill or endorsement. Copy one directory for Codex or Claude Code; use rules/read-only context for other clients. Native discovery is unverified. See the [client install guide](../../installers/client-install.md).

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/productivity-automation/fzf-selection-workflows ~/.codex/skills/fzf-selection-workflows
# 或 / or
cp -R skills/productivity-automation/fzf-selection-workflows ~/.claude/skills/fzf-selection-workflows
```

Example request: Add an fzf project-file selector that handles empty results, cancellation, and filenames with spaces or newlines safely.

Source evidence: [junegunn/fzf](https://github.com/junegunn/fzf), `84303` stars checked at `2026-11-20T09:27:26.409305+00:00`; [GitHub API](https://api.github.com/repos/junegunn/fzf).

Official reference: https://github.com/junegunn/fzf/blob/master/README.md
