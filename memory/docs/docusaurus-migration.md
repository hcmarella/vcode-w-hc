---
name: docusaurus-migration
description: Public docs site migrated from GitBook to a self-hosted Docusaurus instance
metadata:
  type: project
  team: docs
---

The public-facing docs site moved from GitBook to a self-hosted Docusaurus instance, completed 2026-03-20. Internal Confluence usage is unaffected — this only covers externally published docs.

**Why:** GitBook's pricing tier required for the needed seat count became disproportionate to usage; Docusaurus gave equivalent output with docs-as-code (markdown in git) instead of a hosted editor.

**How to apply:** The docs-writer persona should treat public docs as markdown files in the docs site repo going forward, not as GitBook pages — link accordingly when referencing public documentation.
