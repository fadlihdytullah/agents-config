# Engineering Knowledge Docs

A platform-agnostic Agent Skill for feature-centric engineering documentation, written at decision and architecture level (no long code).

## Contents

- `SKILL.md` — structure, writing level, workflow, rules, and validation.
- `references/feature-overview-template.md` — feature parent page.
- `references/technical-design-template.md` — technical design.
- `references/api-spec-template.md` — API contract.
- `references/data-model-template.md` — entities, rules, lifecycle.
- `references/adr-template.md` — architecture decision record.
- `references/architecture-overview-template.md` — system architecture across features.
- `references/documentation-audit-checklist.md` — quality checklist.

## Model

One parent per feature (a Confluence page, Notion page, or `docs/<feature>/` folder) holds every document of that feature. Only the project overview and system architecture sit above features. PRDs are read-only inputs.

Works with hmm-design-review, hmm-discuss and hmm-design: their maps and decisions become the technical design and ADRs.

## Installation

Install the `engineering-knowledge-docs` directory as a skill and keep `references/` next to `SKILL.md`. Configure the documentation platform connector (e.g. Atlassian for Confluence) in the agent; without one the skill writes unpublished Markdown drafts.
