---
name: tauri-desktop-app-development
description: Use when designing, reviewing, debugging, or packaging Tauri desktop applications, including Rust commands, frontend integration, IPC, capabilities, permissions, bundling, and updater behavior.
---

# Tauri Desktop App Development

Use this workflow for Tauri work:

1. Identify the Tauri major version, supported desktop platforms, frontend toolchain, Rust toolchain, bundle target, signing setup, and release channel.
2. Separate frontend state, typed command interfaces, Rust command handlers, asynchronous work, file-system access, shell execution, and platform-specific code.
3. Treat IPC as a security boundary: validate command inputs, keep capabilities narrow, grant only required permissions, and do not expose arbitrary file, shell, or network access.
4. Review window lifecycle, deep links, persistent state, error propagation, CSP, asset loading, and macOS, Windows, and Linux packaging differences.
5. Verify with the project checks plus a packaged or development build on each affected operating system when available.
6. Report unsigned artifacts, updater rollback limits, unsupported platform assumptions, and untested permissions separately.

Do not weaken capabilities, disable security controls, or change signing and updater settings without explaining the release impact.
