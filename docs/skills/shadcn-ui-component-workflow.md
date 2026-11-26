# shadcn-ui-component-workflow

## 中文

用途：构建、审查或改造 shadcn/ui 组件、registry 条目、Tailwind token、Radix primitive、可访问性状态和复制后自维护的组件代码。

Codex、Claude Code 可复制单个目录安装；其他客户端按规则或上下文文档载入，原生发现机制需按版本确认。参见[客户端安装说明](../../installers/client-install.md)。

在本仓库根目录执行；目标 skill 目录须不存在，避免重复复制产生嵌套目录。

安装示例：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/product-design/shadcn-ui-component-workflow ~/.codex/skills/shadcn-ui-component-workflow
cp -R skills/product-design/shadcn-ui-component-workflow ~/.claude/skills/shadcn-ui-component-workflow
```

来源证据：`shadcn-ui/ui`，检查时 stars 为 `129129`，时间 `2026-11-26T09:35:57.869547+00:00`。

## English

Purpose: use this skill to build, review, or adapt shadcn/ui components, registry items, Tailwind tokens, Radix primitives, accessibility states, and copy-paste component ownership.

Copy one directory for Codex or Claude Code. For other clients, load it as rules or context; verify native discovery for the installed version. See the [client install guide](../../installers/client-install.md).

Run from this repository root with absent destination skill directories to avoid nested copies.

Install example:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/product-design/shadcn-ui-component-workflow ~/.codex/skills/shadcn-ui-component-workflow
cp -R skills/product-design/shadcn-ui-component-workflow ~/.claude/skills/shadcn-ui-component-workflow
```

Source evidence: `shadcn-ui/ui`, `129129` stars at `2026-11-26T09:35:57.869547+00:00`.

## 来源链接 / Source links

- Repository: https://github.com/shadcn-ui/ui
- GitHub API evidence: https://api.github.com/repos/shadcn-ui/ui
