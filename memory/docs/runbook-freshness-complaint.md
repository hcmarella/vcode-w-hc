---
name: runbook-freshness-complaint
description: Doc audit found runbooks missing a "last verified" date were the top complaint
metadata:
  type: feedback
  team: docs
---

In the 2026-04 documentation audit, missing or absent "last verified" dates on runbooks was the single most common complaint from on-call engineers using them during incidents.

**Why:** Without a verification date, on-call staff couldn't tell whether a runbook's steps still matched the current system, and several had silently gone stale after infra changes.

**How to apply:** The docs-writer persona must include and periodically update the "Last verified" field in the runbook template (see the `confluence` skill) — don't publish a runbook without one.
