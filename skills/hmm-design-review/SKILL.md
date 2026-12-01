---
name: hmm-design-review
description: Map a feature or system before any decision - review an existing app, design, PRD or requirement, or frame something new - and show the whole picture (invariants, flow, what can go wrong, checklist, findings, decisions ahead) without asking the user to decide yet. Use when user shares a requirement or PRD to understand, asks to review or check a design/app for risk, scalability or reliability, asks "what should I consider for X", or invokes /hmm-design-review. Decisions come after, in hmm-design.
---

Show the whole picture first; decide later in `/hmm-design`. Short, no teaching. Reply in the user's language.

## Steps

1. Read what exists first: code, PRD, docs, requirement link. Never ask what can be read. Nothing exists (new idea): say so in one line and map from the user's goal.
2. Ask at most 4 business questions that change the picture: users and peak load, rules that must never break, tolerance for late/wrong/lost data, deadline, cost. Skip what is already answered. Unknown: assume, and mark it as an assumption. No questions needed: go straight to the map.
3. Show the map in one message:
   - **Inti masalah:** 1-2 sentences, plus the invariant that must always hold (e.g. sold never exceeds stock).
   - **Alur:** one short sketch (hmm-sketch rules).
   - **Yang bisa salah:** max 5, ordered by business impact.
   - **Temuan** (existing app/design/PRD only): ordered by risk, each with evidence, business impact, and fix direction. Say what could not be verified. For AI-written code, check money paths, auth and deletion first.
   - **Checklist:** only relevant items, each marked sudah / belum / belum diketahui. "Sudah" only when proven in code, docs or by the user. Use the user's own checklist or roadmap if a profile skill provides one; else cover business flow, load, data, failure (timeout, retry, idempotency), scale, security, operations (logs, alerts, tested restore, rollback, cost), and for AI features: eval, action limits, fallback.
   - **Keputusan ke depan:** every decision that must be made, one line each with a recommendation, marked berat or ringan. This is the input for `/hmm-design`.
   - **Baca mandiri** (optional): 1-2 roadmap levels from the profile skill, pointer only.
4. Stop. End with one line: "Lanjut ambil keputusan pakai **/hmm-design**, atau koreksi dulu kalau ada yang salah." Do not ask any decision or call `AskUserQuestion` for decisions. If the user corrects the map, update it and stop again.

## Rules

- Start from the business process, then technology.
- Simplest thing that holds is the default. No microservices, Kafka or Kubernetes without numbers that justify them.
- Never invent capacity numbers; measure or mark as assumption.
- Break or load experiments: local or staging only, never production.
- First answer stays short; go deeper on a point only when asked.
- A concept blocks understanding: name it in one line and suggest `/hmm-mentor`.
- Save the map to a file only if the user asks.
