# Client Install Guide / 客户端安装说明

## 中文

这个仓库的目标是让你按需安装单个 skill，而不是把整个仓库塞进每个客户端。

通用步骤：

1. 选择 `registry.json` 中的一个 `slug`。
2. 找到对应目录，例如 `skills/software-engineering-development/systematic-debugging`。
3. 复制这个目录到目标客户端的 skills 目录。
4. 重启或刷新客户端的 skills 索引。

常见路径：

| Client | Suggested install path |
| --- | --- |
| Codex | `~/.codex/skills/<skill-name>` |
| Claude Code | `~/.claude/skills/<skill-name>` |
| Cursor / Windsurf / Continue / Roo Code / Cline | 使用该客户端支持的 project rules、agent rules 或 skills 目录；若没有原生 skills 支持，可把 `SKILL.md` 作为项目级规则引用。 |
| Gemini CLI | 放入项目级 agent/rules 上下文，或在启动提示中引用选中的 `SKILL.md`。 |
| Aider | 将选中的 `SKILL.md` 作为只读约定文档加入仓库，或在会话开始时用 `/read` 载入。 |

示例：

```bash
cp -R skills/software-engineering-development/systematic-debugging ~/.codex/skills/systematic-debugging
cp -R skills/software-engineering-development/systematic-debugging ~/.claude/skills/systematic-debugging
```

按 slug 安装示例：

```bash
skill=rag-pipeline-evaluation
path=$(jq -r --arg skill "$skill" '.skills[] | select(.slug == $skill) | .skill_path' registry.json)
cp -R "$path" "$HOME/.codex/skills/$skill"
```

建议：

- 只安装你当前工作流需要的 skill，减少上下文噪声。
- 如果客户端支持项目级 skills，优先安装到项目目录；如果需要跨项目复用，再安装到用户级目录。
- 使用说明在 `docs/skills/*.md`，agent 运行时读取的是 `SKILL.md`。

## English

This repository is designed for on-demand installation. Prefer copying one selected skill instead of installing the whole repository into every client.

General steps:

1. Pick a `slug` from `registry.json`.
2. Locate the matching folder, for example `skills/software-engineering-development/systematic-debugging`.
3. Copy that folder into the target client's skills directory.
4. Restart or refresh the client's skills index.

Common paths:

| Client | Suggested install path |
| --- | --- |
| Codex | `~/.codex/skills/<skill-name>` |
| Claude Code | `~/.claude/skills/<skill-name>` |
| Cursor / Windsurf / Continue / Roo Code / Cline | Use the client's supported project rules, agent rules, or skills directory. If it has no native skills support, reference `SKILL.md` as a project-level rule. |
| Gemini CLI | Place the selected `SKILL.md` in project-level agent/rules context, or reference it in the startup prompt. |
| Aider | Add the selected `SKILL.md` as a read-only convention document in the repository, or load it with `/read` at session start. |

Example:

```bash
cp -R skills/software-engineering-development/systematic-debugging ~/.codex/skills/systematic-debugging
cp -R skills/software-engineering-development/systematic-debugging ~/.claude/skills/systematic-debugging
```

Install by slug example:

```bash
skill=rag-pipeline-evaluation
path=$(jq -r --arg skill "$skill" '.skills[] | select(.slug == $skill) | .skill_path' registry.json)
cp -R "$path" "$HOME/.codex/skills/$skill"
```

Recommendations:

- Install only the skills you need for the current workflow.
- Prefer project-level installation when supported; use user-level installation for reusable habits.
- Human usage docs live in `docs/skills/*.md`; the agent runtime consumes `SKILL.md`.
