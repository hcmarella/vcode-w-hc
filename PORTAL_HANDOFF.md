# Portal integration spec (for vcode-fr-hc)

This document is the contract between this repo (`vcode-w-hc`) and the separate portal repo that displays its content to end users. Sync is **strictly one-directional**: portal reads from here; nothing in this repo ever calls out to the portal. Build the portal repo separately using this as the spec for what to pull and how to shape it.

## What the portal needs to pull

| Source path | Content | Portal surface |
|---|---|---|
| `.claude/agents/*.md` | Personas | `/api/personas` |
| `.claude/skills/*/SKILL.md` | Skills | `/api/skills` |
| `.claude/commands/*.md` | Slash commands | `/api/commands` |
| `memory/**/*.md` (excluding `MEMORY.md` index files) | Shared team knowledge | `/api/knowledge` |
| `CLAUDE.md` | Repo-level context, shown once as an "about this project" panel | `/api/about` |

Every content file is markdown with YAML frontmatter followed by a body — parse frontmatter as metadata, body as display content (render as markdown).

## Frontmatter schemas to parse

**Agents** (`.claude/agents/*.md`):
```yaml
name: string
description: string
tools: comma-separated string
model: string
```

**Skills** (`.claude/skills/*/SKILL.md`):
```yaml
name: string
description: string
```

**Commands** (`.claude/commands/*.md`):
```yaml
description: string
argument-hint: string
```

**Memory** (`memory/<team>/*.md`):
```yaml
name: string
description: string
metadata:
  type: user | feedback | project | reference
  team: engineering | product | qa | docs
```
The team folder name is redundant with `metadata.team` — treat folder as authoritative if they ever disagree, and flag the mismatch rather than silently picking one.

## Suggested sync mechanism

Mirror the existing `sync_from_vscode_repo.py` pattern already used for this pairing:

1. Accept either a local filesystem path or a git URL (with optional branch/ref) pointing at `vcode-w-hc`.
2. If a git URL, shallow-clone (or `git pull` an existing clone) into a scratch location before reading — never write back to it.
3. Walk the four source globs above, parse frontmatter with a standard YAML front-matter parser, and upsert into the portal's content store (`content/` folder or DB table — portal's choice) keyed by `name` (agents/skills/memory) or file path (commands, which have no `name` field).
4. Records that exist in the portal but no longer exist in the source repo should be marked stale/removed, not silently kept — the portal should reflect deletions, not just additions.
5. Trigger this via both a manual script run and the "Re-sync from GitHub" button in the frontend, per the existing convention.

## Auth / connection notes

- Read-only access is sufficient — the portal never needs write access to `vcode-w-hc`. Use a read-only deploy key or PAT with repo-read scope if pulling over HTTPS/SSH, not a broader-scoped credential.
- No secrets live in `vcode-w-hc` — it's plain markdown. The portal's own Anthropic API key (for its chat backend, if any) is a separate, unrelated credential and should not be conflated with the sync credential.
- Cadence: on-demand (button) plus optional scheduled poll (e.g. every N hours) if the portal wants near-live freshness without manual triggering.

## Open decisions for whoever builds the portal

- Whether personas/skills are just displayed read-only, or whether the portal also lets end users *invoke* them (would require a live Claude Code/API backend, not just static display).
- Whether memory entries need per-team access control in the portal UI, or whether "broadly readable" (as stated in `memory/MEMORY.md`) means all authenticated portal users see everything.
