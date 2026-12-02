# Documentation Audit Checklist

## Discovery
- [ ] Project, platform and feature identified.
- [ ] Existing pages searched before creating new ones; feature parent reused if it exists.
- [ ] Source PRD identified, if applicable.
- [ ] Repositories and implementation references identified.

## Structure
- [ ] Every document of the feature sits under its feature parent.
- [ ] Only Overview and System Architecture sit above features.
- [ ] Confluence child titles prefixed with the feature name; labels added.
- [ ] Each document has one canonical location; no copies.
- [ ] Only needed documents created; no filler sections.

## Writing level
- [ ] Readable without reading code: diagrams and tables over paragraphs.
- [ ] No long code; snippets only where a decision hinges on them.
- [ ] Patterns named by standard term.

## Accuracy
- [ ] Claims checked against evidence.
- [ ] Verified, decision, proposed and assumption distinguished.
- [ ] Accepted ADRs respected; replaced decisions superseded by a new ADR.
- [ ] No PRD content modified.

## Traceability
- [ ] PRD ↔ overview ↔ technical design ↔ ADR ↔ implementation PRs linked.
- [ ] Feature overview "Changes" table updated.
- [ ] System Architecture updated if the system shape changed.

## Publication
- [ ] Publication confirmed by the platform, or output marked as unpublished draft.
