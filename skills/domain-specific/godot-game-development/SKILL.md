---
name: godot-game-development
description: Use when designing, implementing, reviewing, or debugging Godot games, scenes, nodes, scripts, signals, resources, physics, input, or export pipelines.
---

# Godot Game Development

Use a scene- and lifecycle-aware workflow for Godot projects:

1. Map scenes, node ownership, autoloads, resources, scripts, signals, and the target Godot version before changing behavior.
2. Keep gameplay state explicit; review process/physics callbacks, signal connections, input actions, collision layers, and pause behavior.
3. Check resource loading, scene instantiation, multiplayer boundaries, save data, and editor/runtime differences for determinism and portability.
4. Review GDScript or C# typing, node-path assumptions, memory/lifecycle cleanup, and exported project settings.
5. Verify the narrowest scene, script, headless, integration, and export checks available for the project.
6. Report engine-version assumptions, platform gaps, performance risks, and remaining manual-playtest coverage.

Prefer explicit node ownership and signals over hidden global state or fragile scene-tree lookups.
