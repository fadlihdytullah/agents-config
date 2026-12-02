# <Feature> – Technical Design

Decision and architecture level. No long code; link repository paths or PRs instead.

## Metadata
- Project:
- Feature:
- Status: Draft
- Owner:
- Related PRD:
- Related pages:
- Last reviewed:

## 1. Overview
2-3 lines: the change and its intended outcome. Link the PRD; do not copy it.

## 2. Scope
In scope / out of scope, as bullets.

## 3. Current state
Only what is verified, summarized in a few bullets with links to code or pages. "Belum ada" for new features.

## 4. Design
One diagram of the proposed flow and components, then a short responsibility list. Label anything not yet approved as Proposed.

## 5. Key decisions
| Decision | Choice | Why | ADR |
|---|---|---|---|

Heavy decisions link to their ADR; light ones are explained in the row.

## 6. Data and API
Short summary; details live in the Data Model and API Spec pages.

## 7. Failure handling and security
| Concern | Approach (pattern) |
|---|---|

e.g. duplicate requests → idempotency key; dependency down → timeout + retry with backoff; access → authorization on the server.

## 8. Observability and rollout
Logs, metrics and alerts that tell you it broke; rollout steps, feature flag or kill switch, rollback.

## 9. Verification
Break-and-measure tests with pass criteria (local/staging only), and acceptance criteria / what must never happen.

## 10. Risks, assumptions, open questions
Label each as Risk, Assumption, or Open question.
