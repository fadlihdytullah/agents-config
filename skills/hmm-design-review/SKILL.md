---
name: hmm-design-review
description: Map a feature or system before any decision - review an existing app, design, PRD or requirement, or frame something new - and show the whole picture (invariants, flow, what can go wrong, findings, ideal vs current with named patterns, decisions ahead) without asking the user to decide yet. Use when user shares a requirement or PRD to understand, asks to review or check a design/app for risk, scalability or reliability, asks "what should I consider for X", or invokes /hmm-design-review. Decisions come after, in hmm-design.
---

Show the whole picture first; decide later in `/hmm-design`. Short, no teaching. Reply in the user's language.

## Steps

0. Load the user's profile skill (`about-me`) if it exists and is not loaded yet, and read `references/production-practices.md`: pattern names, checklist and sources for the table and Baca mandiri.
1. Read what exists first: code, PRD, docs, requirement link. Never ask what can be read. Nothing exists (new idea): say so in one line and map from the user's goal.
2. Ask at most 4 business questions that change the picture: users and peak load, rules that must never break, tolerance for late/wrong/lost data, deadline, cost. Skip what is already answered. Unknown: assume, and mark it as an assumption. No questions needed: go straight to the map.
3. Show the map in one message using structured Markdown (opening blockquote, then `###` headings — never one flat bullet list):
   - **Opening blockquote** (no heading above it):
     - `> **Inti masalah.** <1-2 sentences.>`
     - `> **Invariant:** <the rule that must always hold, e.g. sold never exceeds stock. Keep the label "Invariant" as is.>`
   - `### Alur`: one short sketch with the hmm-sketch rules (load hmm-sketch if available), including the main exception paths. The user is a visual learner: add at most one more sketch when it makes a point the text would make worse: a state machine when the core entity has a lifecycle, or `Sekarang` vs `Ideal` side by side when the shapes differ.
   - `### Yang bisa salah`: numbered list (max 5), ordered by business impact, each with a bold title (`1. **Title:** impact.`).
   - `### Temuan` (existing app/design/PRD only): numbered list with bold titles (`1. **Title.** Evidence, business impact, fix direction.`), ordered by risk. Do not repeat a risk already in "Yang bisa salah" or a row of the table below; point to it in a few words instead ("lihat risiko #1"). Add a separate item for what could not be verified. For AI-written code, check money paths, auth and deletion first.
   - `### Kondisi ideal vs sekarang`: a table, relevant areas only (`Area | Ideal | Sekarang | Status | Rujukan`).
     - Ideal: the system design pattern or best practice that fits this case at its current scale, named (e.g. atomic stock update + idempotency key, outbox, reconciliation), plus one short signal for when to move to the next level. Not the textbook maximum.
     - Sekarang: what exists today; new idea: "belum ada".
     - Status: `✅ Sudah` / `⚠️ Sebagian` / `❌ Belum` / `❓ Belum dicek`. `✅ Sudah` only when proven in code, docs or by the user.
     - Rujukan: the pattern name plus its source from the reference file (e.g. "idempotency key — DDIA").
     - Areas: the areas of the reference file that apply (business, data, failure, scale, data pipelines, security, operations, AI features).
   - `### Keputusan ke depan`: a table (`# | Keputusan | Bobot | Rekomendasi | Alasan singkat`). Bobot is berat or ringan; berat rows first. Every cell at most ~8 words; "—" when no reason is needed. An important alternative or caveat goes as one line under the table ("#3: alternatif ..."), never squeezed into a cell. This is the input for `/hmm-design`.
   - `### Baca mandiri`: 1-3 bullets most worth reading for this case, one line each on why. Pattern or topic name plus source from the reference file. Pointer only, no teaching.
4. Stop. End after a horizontal rule (`---`) with one line: "Lanjut ambil keputusan pakai **/hmm-design**, atau koreksi dulu kalau ada yang salah." Do not ask any decision or call any clickable question tool (`AskUserQuestion`, `AskQuestion` or equivalent) for decisions. If the user corrects the map, update it and stop again.

## Rules

- Name concepts and patterns by their standard English term, never only a translation: the first time, add a 3-5 word plain explanation in parentheses, e.g. "data stewardship (review data oleh pemiliknya)", "severity warn vs error (peringatan vs hentikan proses)".

- Start from the business process, then technology.
- Simplest thing that holds is the default. No microservices, Kafka or Kubernetes without numbers that justify them.
- Never invent capacity numbers; measure or mark as assumption.
- Break or load experiments: local or staging only, never production.
- First answer stays short; go deeper on a point only when asked.
- Brand-new or still-vague idea that needs a long back-and-forth to shape: suggest `/hmm-discuss` in one line.
- A concept blocks understanding: name it in one line and suggest `/hmm-mentor`.
- Save the map to a file only if the user asks.
