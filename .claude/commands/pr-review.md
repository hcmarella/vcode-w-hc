---
description: Review the current diff (or a specified PR/branch) using the team's PR review checklist and comment conventions
argument-hint: [optional PR number, branch, or path]
---

Use the `pr-review` skill to review: $ARGUMENTS (default to the current uncommitted diff / diff against the base branch if nothing is specified).

Work through every section of the checklist. Report findings grouped by severity (blocking first, then nit), each with a file:line reference. If nothing in a section is wrong, say so briefly rather than omitting the section.
