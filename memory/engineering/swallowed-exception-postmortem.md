---
name: swallowed-exception-postmortem
description: Postmortem lesson — a caught-and-ignored exception in payment retry logic masked a real failure for weeks
metadata:
  type: feedback
  team: engineering
---

A bare `catch` block in the payment retry worker swallowed exceptions silently for roughly three weeks before anyone noticed retries had stopped happening.

**Why:** The catch block was added to "keep the worker alive" after an unrelated transient error, without logging or re-raising, so the failure produced no signal anywhere.

**How to apply:** Never catch broadly without logging the error and either re-raising or explicitly justifying the swallow in a comment. PR review should treat a silent catch block as a blocking finding, not a nit.
