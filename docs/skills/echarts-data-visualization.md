# echarts-data-visualization

## 中文

用途：ECharts 数据可视化。适用于已有项目的实现、排查和验证；不自动安装依赖或发布。

从仓库根目录按需安装（先创建父目录）：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/product-design/echarts-data-visualization ~/.codex/skills/echarts-data-visualization
# Claude Code 可改用 ~/.claude/skills/echarts-data-visualization
```

使用示例：“使用 echarts-data-visualization 检查当前组件的状态更新、生命周期与真实页面表现。”

Codex、Claude Code 使用目录安装；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf 按客户端支持的规则或上下文引用 SKILL.md；Aider 可用 `/read` 加载。不代表已逐客户端验证原生 skill 支持。详见 [客户端说明](../../installers/client-install.md)。

来源：[apache/echarts](https://github.com/apache/echarts)；2026-11-09T09:35:36Z 检查为 **67696** stars；[GitHub API 证据](https://api.github.com/repos/apache/echarts)。[官方文档](https://echarts.apache.org/handbook/en/concepts/chart-size/)。这是本仓库编写的流程适配，不是上游发布的 skill。

## English

Purpose: ECharts data visualization. Implement, diagnose, and verify existing projects; dependency installation and publishing require task authorization.

From the repository root, install only this folder:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/product-design/echarts-data-visualization ~/.claude/skills/echarts-data-visualization
# For Codex use ~/.codex/skills/echarts-data-visualization
```

Example: “Use echarts-data-visualization to inspect state updates, lifecycle handling, and behavior in the consuming page.”

Codex and Claude Code use directory installation. Other listed clients can reference SKILL.md through their supported rules/context mechanisms; Aider can load it with `/read`. Native skill discovery has not been tested across these clients. See the [client guide](../../installers/client-install.md).

Source: [apache/echarts](https://github.com/apache/echarts), **67696** stars checked at 2026-11-09T09:35:36Z; [GitHub API evidence](https://api.github.com/repos/apache/echarts). [Official documentation](https://echarts.apache.org/handbook/en/concepts/chart-size/). This is a hub-authored workflow adapter, not an upstream-published skill.
