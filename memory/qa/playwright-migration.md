---
name: playwright-migration
description: E2E test suite migrated from Selenium to Playwright
metadata:
  type: project
  team: qa
---

The end-to-end test suite was migrated from Selenium to Playwright, completed 2026-05-15. All new e2e tests should be written in Playwright; the last Selenium tests are being retired incrementally.

**Why:** Selenium's flake rate on the checkout flow was over 12%, largely from brittle explicit waits; Playwright's auto-waiting cut that substantially in the pilot.

**How to apply:** The qa-engineer persona should write new e2e tests in Playwright and flag any remaining Selenium test it touches as a migration candidate rather than patching it in place.
