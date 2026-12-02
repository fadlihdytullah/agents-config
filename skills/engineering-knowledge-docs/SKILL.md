---
name: engineering-knowledge-docs
description: Platform-agnostic engineering knowledge management, feature-centric and decision-level. Create, update, organize and audit technical documentation - feature overview, technical design, API spec, data model, ADRs, system architecture - with every document of a feature under one parent (folder or Confluence page). PRDs are read-only inputs. Supports Confluence, Notion, Google Docs and Markdown repositories. Use when the user asks to document a feature or change, write a technical design, API spec, data model or ADR, turn a design-review map or design decisions into docs, update or audit engineering docs, or invokes /engineering-knowledge-docs.
---

# Engineering Knowledge Docs

## Objective

Keep a traceable, current engineering knowledge base that a manager or architect can read without reading code: what was built, why, how the parts connect, and what was decided.

PRDs are read-only sources of product requirements. Never create or modify PRDs.

## Writing level

- Write at decision and architecture level: flows, responsibilities, contracts, data ownership, trade-offs, risks.
- No long code. A snippet of a few lines only when a decision hinges on it; otherwise point to the repository path or PR.
- Prefer a diagram or table over paragraphs. One diagram per idea.
- Name patterns by their standard term (e.g. idempotency key, outbox), with a short plain explanation the first time. Use `../hmm-design-review/references/production-practices.md` for names and sources when available.
- Write in the user's language; technical terms stay in English.

## Structure: one parent per feature

Every document of a feature lives under that feature's parent. Only two documents sit above features, because they span all of them.

```text
<Project>                          (Confluence space / root folder)
├── Overview                       feature list, status, owners, links
├── System Architecture            one living page across features
└── <Feature>                      parent page = feature overview
    ├── <Feature> – Technical Design
    ├── <Feature> – API Spec       only if the feature has APIs
    ├── <Feature> – Data Model     only if the feature changes data
    └── <Feature> – Decisions
        └── ADR-<nnn> <Feature> – <title>
```

- Create only the documents the feature needs. A small change may need only the overview and a short technical design.
- Each document has one canonical location. Other pages link to it, never copy it.
- A later change to an existing feature updates that feature's pages and adds a "Changes" entry on its overview (PRD ID, date, summary, link). Do not create a new feature parent for it.
- System Architecture is updated only when the change alters the system shape (new component, integration, data store, or boundary).

### Platform mapping

- **Confluence or a similar wiki** (any app with spaces and parent/child pages): space → parent pages → child pages as above. Prefix child page titles with the feature name, so titles stay unique and searchable. The feature overview content goes on the parent page itself. Add labels or tags if the app supports them: feature slug (e.g. `flash-sale`) and document type (`technical-design`, `api-spec`, `data-model`, `adr`).
- **Notion / Google Docs:** same hierarchy with pages or folders.
- **Markdown repository:** `docs/<feature-slug>/` with `README.md` (overview), `technical-design.md`, `api-spec.md`, `data-model.md`, `decisions/adr-<nnn>-<slug>.md`; `docs/README.md` and `docs/architecture.md` at the top.
- **No platform access:** write Markdown drafts in the same hierarchy and mark them clearly as unpublished drafts. Never claim publication without confirmation from the platform.

## Templates

Load only the template being written, from `references/`:

| Document | Template |
|---|---|
| Feature overview | `feature-overview-template.md` |
| Technical design | `technical-design-template.md` |
| API spec | `api-spec-template.md` |
| Data model | `data-model-template.md` |
| ADR | `adr-template.md` |
| System architecture | `architecture-overview-template.md` |
| Audit | `documentation-audit-checklist.md` |

Skip template sections that do not apply; never fill them with filler.

## Inputs from design skills

When the conversation has a map from hmm-design-review or hmm-discuss, or a recap from hmm-design:

- Inti masalah, Invariant, Alur, Yang bisa salah → feature overview and technical design.
- Kondisi ideal vs sekarang → technical design (risks and gaps).
- Each heavy decision taken → one ADR. Light decisions → a short table in the technical design.
- Break tests and the agent spec → technical design, "Verification".

Record only what was decided or verified; open items stay as open questions.

## Workflow

1. **Discover:** identify project, platform, feature, source PRD. Search existing pages before creating anything; a feature parent may already exist.
2. **Analyze:** read the PRD, the design maps, and the code when available. Separate verified facts, decisions, proposals and assumptions.
3. **Plan:** list which pages to create, update, or only link, and say it in a few lines before writing. Prefer the smallest useful set.
4. **Write:** create or update pages under the feature parent; add cross-links (PRD ↔ overview ↔ design ↔ ADR ↔ implementation PRs).
5. **Validate:** use the audit checklist: claims backed by evidence, no duplicates, links work, assumptions labeled, PRD untouched.

## Metadata

Use applicable metadata: title, project, feature, document type, status, owner, related PRD, related pages, repository references, last reviewed. Never invent identifiers, owners, dates, or approval status.

Statuses: Draft, In Review, Approved, Deprecated, Superseded.

## Evidence and accuracy

| Classification | Meaning |
|---|---|
| Verified | Confirmed by implementation or an authoritative source |
| Decision | Explicitly accepted technical decision |
| Proposed | Suggested approach awaiting approval |
| Assumption | Unverified information |

Never present a proposal or assumption as existing implementation. Never silently change an accepted decision: record a new ADR that supersedes it.

## Safety rules

- PRDs are read-only.
- Inspect existing pages before updating them; preserve useful content.
- Do not invent implementation details, decisions, owners or dates.
- Do not create duplicate canonical pages.
- Do not claim publication without confirmation.

## Completion report

Report briefly: pages created, updated, and only linked; where they live (feature parent); outstanding assumptions or open questions; whether they are published or still drafts.
