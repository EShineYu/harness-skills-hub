---
name: vscode-extension-development
description: Use when creating, reviewing, testing, packaging, or debugging Visual Studio Code extensions, including manifests, commands, contributions, webviews, language features, and activation behavior.
---

# VS Code Extension Development

Use this workflow for Visual Studio Code extensions:

1. Identify the supported VS Code engine range, extension host target, activation events, package manifest contributions, workspace trust needs, and user-facing commands before changing behavior.
2. Keep `package.json` commands, menus, configuration, views, languages, grammars, and capabilities consistent with the implemented extension API and localized presentation text.
3. Register disposables predictably, scope file and workspace access to the active trusted workspace, and make command failures actionable without hiding errors.
4. Treat webviews as untrusted boundaries: use a restrictive content security policy, message validation, narrow resource roots, and no unchecked HTML or command-URI interpolation.
5. Run the applicable compile, lint, extension-host tests, and package validation; verify activation, command behavior, settings changes, and deactivation on a representative workspace.

Do not publish, install globally, or request broad filesystem, shell, or network access merely to simplify an extension workflow.
