---
name: decision-records-space
description: All architecture decision records live in the Confluence space ENG-DECISIONS, not per-team spaces
metadata:
  type: reference
  team: docs
---

Architecture and cross-team decision records belong in the Confluence space `ENG-DECISIONS`, not scattered across individual team spaces.

**Why:** Decisions were previously duplicated or lost across per-team spaces, making them hard to find later and occasionally leading to contradictory decisions being made twice.

**How to apply:** When the docs-writer persona drafts a decision record via the `confluence` skill, target `ENG-DECISIONS` as the space unless the decision is genuinely scoped to one team's internal process.
