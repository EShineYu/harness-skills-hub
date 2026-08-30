---
name: docsify-documentation-site
description: Use when creating, reviewing, or maintaining a Docsify static documentation site and its navigation.
---

# Docsify Documentation Site

1. Define the audience, content ownership, navigation hierarchy, versioning policy, and deployment base path before adding pages or plugins.
2. Keep Markdown as the source of truth and configure sidebar, navbar, aliases, and repository links around stable information architecture rather than file-system accidents.
3. Use plugins only when their browser-side loading, compatibility, and security behavior are understood; constrain custom HTML and avoid unsafe dynamic content.
4. Validate local serving and the deployed base path, then check first-load navigation, deep links, anchors, search if enabled, mobile layout, and browser-console errors.
5. Maintain link and asset checks in CI where practical, and preserve redirects or aliases for renamed public pages.

Do not treat client-side navigation success from the site root as proof that deploy-time deep links work.
