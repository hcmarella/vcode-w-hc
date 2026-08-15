# Team memory index

This is shared, cross-team knowledge — decisions, conventions, and context that should outlive any single conversation or ticket. It's distinct from any individual's personal Claude Code memory; everything here is meant to be readable by every persona in this repo and synced out to the portal.

## Schema

Each memory file lives under its team folder and starts with frontmatter:

```markdown
---
name: kebab-case-slug
description: one-line summary, specific enough to judge relevance at a glance
metadata:
  type: user | feedback | project | reference
  team: engineering | product | qa | docs
---

Body: lead with the fact/decision, then **Why:** and **How to apply:** lines.
Link related entries with [[other-slug]].
```

- `type` follows the same categories as personal memory (user context, feedback/lessons learned, project state, external references) — see each agent persona for how it uses these.
- `team` should match the owning folder. Cross-team entries can list a primary team and link out via `[[slug]]`.
- Keep entries current — stale team memory misleads every persona and teammate that reads it, not just one person.

## Folders

- `memory/engineering/` — technical decisions, architecture notes, incident lessons
- `memory/product/` — requirements context, prioritization decisions, stakeholder constraints
- `memory/qa/` — recurring bug patterns, flaky-test notes, test-environment quirks
- `memory/docs/` — documentation ownership, Confluence space structure, style decisions

Each folder currently holds 4 entries (one per `type`) as **synthetic seed data** for testing the portal sync/frontend end-to-end before real team knowledge accumulates here. Delete or replace them as real entries get added — don't let them linger and get mistaken for actual decisions.

## Sync note

This folder is read by the portal sync script (see `PORTAL_HANDOFF.md` at the repo root) and published as team-visible content. Don't put anything here that shouldn't be broadly visible.
