---
name: flutter-mobile-app-development
description: Use when designing, implementing, reviewing, testing, or releasing Flutter applications across widget, state, navigation, platform, and build concerns.
---

# Flutter Mobile App Development

1. Establish the supported platforms, Flutter and Dart versions, state ownership, navigation model, accessibility expectations, offline behavior, and release channels before changing an app.
2. Keep widgets focused on presentation, model asynchronous and error states explicitly, and place business logic and side effects behind testable boundaries.
3. Review rebuild scope, keys, controllers, image and list lifecycles, platform channels, deep links, permissions, and localization for device-specific failure modes.
4. Test representative unit, widget, and integration paths on the affected platform; include keyboard, screen-reader, narrow-screen, offline, and interrupted-resume behavior when relevant.
5. Treat signing, bundle identifiers, store metadata, runtime permissions, API keys, and release artifacts as environment-specific delivery inputs, not source defaults.
6. Report platforms tested, state and navigation assumptions, accessibility outcomes, build and signing status, known device limitations, and rollback or staged-release plan.

Never embed production API keys, signing certificates, provisioning profiles, or user data in source, screenshots, logs, or generated artifacts.
