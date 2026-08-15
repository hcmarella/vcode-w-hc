---
name: bug-severity-slas
description: Bug severity levels and their response-time SLAs by customer tier
metadata:
  type: reference
  team: qa
---

Severity levels: Blocker (production down / data loss) — 1 hour response, all tiers. High (major feature broken) — 4 hours for enterprise, next business day for self-serve. Medium/Low — triaged in normal sprint planning.

**Why:** Enterprise contracts include explicit SLA commitments that self-serve does not; the tiering exists to keep contractual obligations distinct from best-effort support.

**How to apply:** When the qa-engineer persona triages a bug, check customer tier before assigning severity-driven urgency — the same symptom can carry a different SLA depending on who reported it.
