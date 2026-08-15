---
name: repro-video-requirement
description: UI bugs require a repro video attached before triage proceeds
metadata:
  type: user
  team: qa
---

Any bug report describing a UI/visual issue needs a screen-recorded repro attached before it moves past initial triage.

**Why:** Written repro steps for visual bugs (misalignment, animation glitches, rendering artifacts) were consistently ambiguous enough that engineers couldn't reproduce roughly half of them on the first attempt.

**How to apply:** The qa-engineer persona should request a repro video for any UI-flavored bug that lacks one, rather than attempting to triage from a text description alone.
