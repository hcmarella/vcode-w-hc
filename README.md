# vcode-w-hc

Source-of-truth repo for team personas, skills, commands, and shared memory used with Claude Code. Open this folder in VS Code with the Claude Code extension installed — no extra setup needed, it's a native Claude Code project.

See [CLAUDE.md](CLAUDE.md) for the full structure and conventions, and [PORTAL_HANDOFF.md](PORTAL_HANDOFF.md) for the spec used to sync this content into the separate portal repo.

## Quick reference

- Personas: `.claude/agents/` — `engineer`, `product-manager`, `qa-engineer`, `docs-writer`, `integration-reviewer`
- Skills: `.claude/skills/` — `jira`, `confluence`, `pr-review`
- Commands: `.claude/commands/` — `/jira-ticket`, `/confluence-doc`, `/pr-review`
- Shared team memory: `memory/` (see `memory/MEMORY.md` for schema)