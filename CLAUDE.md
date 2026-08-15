# vcode-w-hc

Source of truth for this team's Claude Code personas, skills, commands, and shared memory. This repo *is* the Claude Code project — open it in VS Code with the Claude Code extension and everything below loads automatically.

## What's here

- `.claude/agents/` — personas (subagents) for each team role: `engineer`, `product-manager`, `qa-engineer`, `docs-writer`, `integration-reviewer`. Invoke by name or let Claude Code route to one based on the task.
- `.claude/skills/` — workflow skills: `jira` (ticket templates + triage), `confluence` (doc templates + style), `pr-review` (review checklist). These are template/checklist skills, not live API integrations — see each `SKILL.md` for how to wire up real API access later if needed.
- `.claude/commands/` — slash commands (`/jira-ticket`, `/confluence-doc`, `/pr-review`) that invoke the corresponding skill directly.
- `memory/` — shared team memory, organized by team folder (`engineering/`, `product/`, `qa/`, `docs/`). See `memory/MEMORY.md` for the schema. This is distinct from any individual's personal Claude Code memory — everything here is meant to be broadly readable and gets synced to the portal.
- `PORTAL_HANDOFF.md` — spec for the separate portal repo that displays this content to end users.

## Conventions

- New persona → add a file to `.claude/agents/` with the standard frontmatter (`name`, `description`, `tools`, `model`). The `description` field drives auto-routing, so make it specific about when to use that persona.
- New workflow → add a `.claude/skills/<name>/SKILL.md`, and optionally a matching slash command in `.claude/commands/` if it's invoked often enough to deserve a shortcut.
- New durable fact/decision → goes in `memory/<team>/`, not inline in a conversation or a Confluence page alone. The `docs-writer` persona is responsible for keeping this current.
- This repo never talks to the portal directly — sync is one-directional and pulled from the portal side (see `PORTAL_HANDOFF.md`). Don't add push/webhook logic here.

## Working in this repo

- Prefer editing an existing persona/skill/memory file over creating a near-duplicate.
- Keep `description` frontmatter fields specific — they're how Claude Code decides which agent/skill to use, and how the portal will index content for search.
- If a skill's templates and a persona's instructions drift out of sync (e.g. `jira-ticket.md` command references a template that no longer exists in the `jira` skill), fix both together.
