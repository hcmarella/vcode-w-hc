---
name: jira
description: Use when drafting, refining, or triaging Jira tickets (stories, bugs, tasks) — provides the team's ticket templates, required fields, and triage checklist. This is a workflow/template skill, not a live Jira API integration; it does not create or fetch tickets directly.
---

# Jira workflow skill

This skill standardizes how tickets get drafted so any persona (or teammate) produces consistent, actionable Jira content. It does not connect to a live Jira instance — output is markdown meant to be pasted into Jira, or handed to whatever integration does the actual write.

## Ticket templates

### Story
```
Title: <verb-first, user-facing outcome>
As a <role>, I want <capability>, so that <benefit>.

Acceptance criteria:
- [ ] <testable condition>
- [ ] <testable condition>

Non-goals:
- <explicitly out of scope>

Notes / links: <Confluence page, related tickets>
```

### Bug
```
Title: <symptom, not root cause>
Environment: <where observed>
Repro steps:
1. ...
2. ...
Expected: <what should happen>
Actual: <what happens instead>
Severity: <blocker | high | medium | low>
Notes / links: <logs, related tickets>
```

### Task
```
Title: <action to take>
Why: <the driving reason, one line>
Definition of done: <concrete, checkable>
```

## Triage checklist

Before a ticket is considered ready for engineering:
- [ ] Title describes the outcome, not the implementation
- [ ] Acceptance criteria are testable (a QA persona could write test cases from them alone)
- [ ] Non-goals are stated if scope could plausibly be misread as larger
- [ ] Linked to relevant Confluence context if any exists
- [ ] Severity/priority set with a stated reason, not left default

## When live Jira access exists

If this project later has a Jira MCP server or API integration configured, use it to actually create/update/query tickets — this skill still governs the *content* (templates, checklist) regardless of how the ticket gets written into Jira.
