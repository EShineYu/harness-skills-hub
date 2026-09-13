---
name: hugo-documentation-site
description: Use when creating, restructuring, reviewing, or debugging Hugo documentation or content sites, including content front matter, templates, taxonomies, modules, multilingual routes, and builds.
---

# Hugo Documentation Site

Use this workflow for Hugo sites:

1. Identify the Hugo version, repository root, config format, content and layout mounts, theme or modules, base URL, deployment target, and language setup.
2. Keep front matter, archetypes, taxonomies, permalinks, aliases, menus, section layout, and multilingual routes aligned with the information architecture.
3. Review templates, shortcodes, Markdown rendering, assets, data files, and resource pipelines for escaping, broken links, stale references, and environment-specific behavior.
4. Preserve published URLs when moving content; use aliases or explicit redirects and verify canonical, pagination, sitemap, RSS, and robots output.
5. Run the narrowest relevant `hugo` build or link check, inspect generated routes and assets, and report base-path, external-link, and translation assumptions.

Do not reorganize content or menus merely for symmetry when it makes task-oriented documentation harder to find.
