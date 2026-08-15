---
name: pr-review
description: Use when reviewing a pull request or a local diff for correctness, test coverage, and scope creep — whether self-reviewing before opening a PR or reviewing someone else's. Provides the team's review checklist and comment conventions.
---

# PR review skill

A shared checklist so reviews are consistent across personas and teammates, independent of who's reviewing.

## Review checklist

**Correctness**
- [ ] Does the diff do what the PR description/ticket claims?
- [ ] Are edge cases (empty input, nulls, concurrent access, error paths) handled or explicitly out of scope?
- [ ] Any change that could break behavior for existing callers?

**Scope**
- [ ] Does the diff match the linked ticket's stated scope — no unrelated drive-by changes bundled in?
- [ ] Any dead code, debug logging, or commented-out blocks left behind?

**Tests**
- [ ] New behavior has a corresponding test; changed behavior has an updated one
- [ ] Tests assert on outcomes, not implementation details that will make them brittle

**Clarity**
- [ ] Names, structure, and comments (where present) make the "why" legible to a future reader
- [ ] No premature abstraction for cases that don't exist yet

## Comment conventions

- Prefix blocking issues with `blocking:` and non-blocking suggestions with `nit:` so authors can triage at a glance.
- Point at the specific line/file; don't describe a problem without locating it.
- If proposing an alternative approach, say why it's better — not just "I'd do it differently."

## Severity guide

| Finding | Action |
|---|---|
| Bug that ships broken behavior | blocking |
| Missing test for new logic | blocking |
| Scope creep unrelated to the ticket | blocking (split it out) |
| Style/naming preference | nit |
| Hypothetical future concern with no current failure case | drop it — don't request speculative work |
