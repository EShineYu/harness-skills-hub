# ripgrep-repository-search

## 中文

用途：可靠定位代码、解释忽略规则导致的漏搜，并生成可供脚本读取的搜索结果。

本仓库维护的工具工作流适配版，不代表上游官方技能或背书。Codex、Claude Code 可复制单个目录；其他客户端通过规则或只读上下文载入。未验证原生自动发现。详见[客户端安装说明](../../installers/client-install.md)。

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/productivity-automation/ripgrep-repository-search ~/.codex/skills/ripgrep-repository-search
# 或 / or
cp -R skills/productivity-automation/ripgrep-repository-search ~/.claude/skills/ripgrep-repository-search
```

使用示例：查找这个仓库中指定字面量；解释隐藏文件和 gitignore 的影响，区分没有匹配与命令失败。

来源证据：[BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep)，stars `70085`，检查时间 `2026-11-20T09:27:26.700108+00:00`；[GitHub API](https://api.github.com/repos/BurntSushi/ripgrep)。

官方参考：https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md

## English

Purpose: Reliably locate code, diagnose ignore-related omissions and produce machine-readable search results.

This repository maintains a tool-workflow adapter, not an upstream official skill or endorsement. Copy one directory for Codex or Claude Code; use rules/read-only context for other clients. Native discovery is unverified. See the [client install guide](../../installers/client-install.md).

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/productivity-automation/ripgrep-repository-search ~/.codex/skills/ripgrep-repository-search
# 或 / or
cp -R skills/productivity-automation/ripgrep-repository-search ~/.claude/skills/ripgrep-repository-search
```

Example request: Find this literal in the repository; explain hidden/ignored paths and distinguish no matches from command failure.

Source evidence: [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep), `70085` stars checked at `2026-11-20T09:27:26.700108+00:00`; [GitHub API](https://api.github.com/repos/BurntSushi/ripgrep).

Official reference: https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md
