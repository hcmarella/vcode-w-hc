---
name: flaky-toast-timing
description: Recurring flaky-test pattern in tests that assert on toast notification timing
metadata:
  type: feedback
  team: qa
---

Tests that assert a toast notification appears within a fixed millisecond window are the most common source of flaky CI failures, accounting for roughly a third of flaky-test reopens in the last quarter.

**Why:** Toast animation duration varies slightly under CI load, so fixed-timeout assertions pass locally but flake under parallel CI runners.

**How to apply:** Review any new test asserting on toast/notification timing for a polling or "wait until visible" pattern instead of a fixed sleep/timeout.
