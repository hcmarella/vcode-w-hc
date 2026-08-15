---
name: confluence
description: Use when drafting or restructuring documentation meant for Confluence — design docs, decision records, runbooks, onboarding pages. Provides page templates and a style checklist. This is a template/style skill, not a live Confluence API integration.
---

# Confluence documentation skill

Standardizes how documentation gets drafted so pages are consistent and easy to find later, regardless of who or what wrote them. Output is markdown intended for Confluence — this skill does not publish pages itself.

## Page templates

### Decision record
```
# <Decision title>
Status: <proposed | accepted | superseded by [[...]]>
Date: <YYYY-MM-DD>

## Context
<the problem or forces at play, in 2-4 sentences>

## Decision
<what was decided, stated plainly>

## Consequences
<what this makes easier, what it makes harder, what it rules out>
```

### Runbook
```
# <System/process name> runbook
Owner: <team>
Last verified: <YYYY-MM-DD>

## When to use this
<trigger condition>

## Steps
1. ...
2. ...

## If it doesn't work
<escalation path>
```

### Onboarding / reference page
```
# <Topic>
Audience: <who this is for>

## Summary
<one paragraph, assumes no prior context>

## Detail
<sections as needed>

## Related
<links to other pages, tickets, repos>
```

## Style checklist

- [ ] Title is a noun phrase, not a sentence
- [ ] First paragraph gives someone with zero context enough to decide if they need to keep reading
- [ ] States the "why," not just the "what" — code/config already shows what; docs should carry the reasoning
- [ ] Dated, so staleness is visible
- [ ] Links to related pages/tickets/repos rather than restating their content

## When live Confluence access exists

If this project later has a Confluence MCP server or API integration configured, use it to actually publish/update pages — this skill still governs the *content* (templates, style) regardless of how the page gets written into Confluence.
