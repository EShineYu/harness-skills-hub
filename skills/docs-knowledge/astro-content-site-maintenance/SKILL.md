---
name: astro-content-site-maintenance
description: Use when building, repairing, or reviewing Astro content sites, content collections, integrations, islands, MDX, routing, static output, performance, or documentation-site workflows.
---

# Astro Content Site Maintenance

Use this workflow for Astro sites:

1. Identify the Astro version, adapter, rendering mode, integrations, content collections, package manager, and build command.
2. Inspect routes, layouts, islands, MDX/content schema, image handling, redirects, and deployment target before changing structure.
3. Separate content modeling, component hydration, static generation, server rendering, SEO metadata, and performance concerns.
4. Prefer content collection schemas and local layout changes over broad rewrites of routing or rendering mode.
5. Check hydration boundaries, client directives, generated paths, asset optimization, accessibility, and broken internal links.
6. Verify with the narrowest build or check command first, then run the full site build when routing or content schema changed.
7. Report changed content contracts, generated routes, client JavaScript impact, and deployment assumptions.

Do not add client-side hydration unless the page requires real interactivity.
