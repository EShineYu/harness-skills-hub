---
name: webpack-bundler-configuration
description: Use when designing, reviewing, or debugging webpack builds, module resolution, loaders, plugins, code splitting, caching, assets, or production bundles.
---

# Webpack Bundler Configuration

Review webpack configurations as reproducible build contracts:

1. Trace entries, targets, output paths, module resolution, aliases, extensions, loaders, and plugin ordering.
2. Separate development and production modes; check source maps, persistent caching, environment injection, and reproducible outputs.
3. Review code splitting, dynamic imports, chunk naming, asset hashing, tree-shaking, side effects, and preload behavior.
4. Check TypeScript/Babel, CSS, images, and worker handling for duplicated transforms and unsafe loader boundaries.
5. Inspect bundle size, dependency duplication, circular imports, public paths, and runtime chunk assumptions.
6. Run a clean build plus representative browser/runtime smoke tests, and verify emitted assets and source-map policy.

Do not treat a zero-error compilation as proof that the runtime chunks, cache invalidation, or production asset paths are correct.
