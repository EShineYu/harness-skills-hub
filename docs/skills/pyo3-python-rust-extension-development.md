# pyo3-python-rust-extension-development

## 中文

用途：开发或排查 PyO3 原生 Python 模块及 Rust/Python 边界，覆盖对象生命周期、异常、解释器线程访问和 wheel 导入。

Codex、Claude Code 可复制单个目录；其他客户端按规则/只读上下文载入，未验证原生自动发现。详见[客户端安装说明](../../installers/client-install.md)。

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/software-engineering-development/pyo3-python-rust-extension-development ~/.codex/skills/pyo3-python-rust-extension-development
# 或 / or
cp -R skills/software-engineering-development/pyo3-python-rust-extension-development ~/.claude/skills/pyo3-python-rust-extension-development
```

使用示例：排查这个 PyO3 包构建成功却无法 import 的问题；核对模块名称、解释器及 wheel，并验证 Python 实际调用。

来源证据：[PyO3/pyo3](https://github.com/PyO3/pyo3)，stars `16338`，检查时间 `2026-11-19T09:34:44.433127+00:00`；[GitHub API](https://api.github.com/repos/PyO3/pyo3)。

官方文档: https://pyo3.rs/

## English

Purpose: Build or debug PyO3 native Python modules and Rust/Python boundaries, including ownership, exceptions, interpreter attachment, and wheel imports.

Copy one directory for Codex or Claude Code; use rules/read-only context for other clients. Native discovery is unverified. See the [client install guide](../../installers/client-install.md).

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/software-engineering-development/pyo3-python-rust-extension-development ~/.codex/skills/pyo3-python-rust-extension-development
# 或 / or
cp -R skills/software-engineering-development/pyo3-python-rust-extension-development ~/.claude/skills/pyo3-python-rust-extension-development
```

Example request: Diagnose a PyO3 package that builds but fails to import; check module naming, interpreter selection, wheel compatibility, and an actual Python call.

Source evidence: [PyO3/pyo3](https://github.com/PyO3/pyo3), `16338` stars checked at `2026-11-19T09:34:44.433127+00:00`; [GitHub API](https://api.github.com/repos/PyO3/pyo3).

Official documentation: https://pyo3.rs/
