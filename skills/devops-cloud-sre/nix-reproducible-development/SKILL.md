---
name: nix-reproducible-development
description: Use when creating, reviewing, or troubleshooting Nix flakes, derivations, dev shells, overlays, and reproducible developer environments.
---

# Nix Reproducible Development

Use this workflow for Nix changes:

1. Locate flake inputs, system targets, package outputs, overlays, modules, lock files, and the exact evaluation or build command.
2. Preserve reproducibility by pinning inputs, keeping platform assumptions explicit, and avoiding undeclared network, environment, or impurity dependencies.
3. Trace option precedence and dependency propagation across flake outputs, modules, shells, and CI; distinguish evaluation failures from build or runtime failures.
4. Validate with targeted `nix flake check`, evaluation, and build commands, recording the platform, input revision, cache behavior, and any unverified binary or deployment risk.
