---
name: appium-mobile-test-automation
description: Use when designing, reviewing, debugging, or stabilizing Appium mobile end-to-end tests for Android or iOS, including drivers, capabilities, device setup, locators, gestures, and CI execution.
---

# Appium Mobile Test Automation

Use this workflow for Appium test changes:

1. Confirm the app build, Android or iOS versions, device or emulator, driver, test accounts, and ownership of every target before running tests.
2. Inspect server and driver versions, capabilities, reset behavior, permissions, launch state, and the test fixture path before changing locators or waits.
3. Prefer accessibility identifiers and state-based assertions; make synchronization explicit and avoid fixed delays, coordinate-only gestures, and production data dependencies.
4. Keep scenarios isolated, restore test state, capture useful artifacts on failure, and distinguish app defects from device, driver, or infrastructure failures.
5. Run the smallest affected scenario first, then the relevant device matrix or CI suite; report platform coverage and untested compatibility risk.

Do not reset, scan, or operate devices, accounts, or environments that are not explicitly authorized for testing.
