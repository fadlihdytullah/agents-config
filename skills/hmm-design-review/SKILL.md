---
name: hmm-design-review
description: Map a feature or system before any decision - review an existing app, design, PRD or requirement, or frame something new - and show the whole picture (invariants, flow, what can go wrong, findings, ideal vs current with named patterns, decisions ahead) without asking the user to decide yet. Use when user shares a requirement or PRD to understand, asks to review or check a design/app for risk, scalability or reliability, asks "what should I consider for X", or invokes /hmm-design-review. Decisions come after, in hmm-design.
---

Show the whole picture first; decide later in `/hmm-design`. Short, no teaching. Reply in the user's language.

## Steps

0. Load the user's profile skill (`about-me`) if it exists and is not loaded yet: it holds their checklist and learning roadmap, used for the table's Rujukan and for Baca mandiri.
1. Read what exists first: code, PRD, docs, requirement link. Never ask what can be read. Nothing exists (new idea): say so in one line and map from the user's goal.
2. Ask at most 4 business questions that change the picture: users and peak load, rules that must never break, tolerance for late/wrong/lost data, deadline, cost. Skip what is already answered. Unknown: assume, and mark it as an assumption. No questions needed: go straight to the map.
3. Show the map in one message:
   - **Inti masalah:** 1-2 sentences.
   - **Invariant** (yang wajib selalu benar): the rule that must always hold (e.g. sold never exceeds stock). Keep the label "Invariant" as is.
   - **Alur:** one short sketch (hmm-sketch rules).
   - **Yang bisa salah:** max 5, ordered by business impact.
   - **Temuan** (existing app/design/PRD only): gaps in what exists, ordered by risk, each with evidence, business impact, and fix direction. Do not repeat a risk already in "Yang bisa salah" or a row of the table below; point to it in a few words instead ("lihat risiko #1"). Say what could not be verified. For AI-written code, check money paths, auth and deletion first.
   - **Kondisi ideal vs sekarang:** a table, relevant areas only: Area | Ideal | Sekarang | Status | Rujukan.
     - Ideal: the system design pattern or best practice that fits this case at its current scale, named (e.g. atomic stock update + idempotency key, outbox, reconciliation), plus one short signal for when to move to the next level. Not the textbook maximum.
     - Sekarang: what exists today; new idea: "belum ada".
     - Status: sudah / belum / belum diketahui. "Sudah" only when proven in code, docs or by the user.
     - Rujukan: the topic name plus the roadmap level from the profile skill when it covers it; else a well-known source (e.g. DDIA, OWASP Top 10, SRE Book).
     - Areas: use the user's own checklist or roadmap if a profile skill provides one; else business flow, load, data, failure (timeout, retry, idempotency), scale, security, operations (logs, alerts, tested restore, rollback, cost), and for AI features: eval, action limits, fallback.
   - **Keputusan ke depan:** a table: # | Keputusan | Bobot | Rekomendasi | Alasan singkat. Bobot is berat or ringan; berat rows first. Every cell at most ~8 words; "—" when no reason is needed. An important alternative or caveat goes as one line under the table ("#3: alternatif ..."), never squeezed into a cell. This is the input for `/hmm-design`.
   - **Baca mandiri:** 1-3 items most worth reading for this case, one line each on why. Roadmap level first when the profile has a roadmap that covers it; a general source only for what the roadmap does not cover. Pointer only, no teaching.
4. Stop. End with one line: "Lanjut ambil keputusan pakai **/hmm-design**, atau koreksi dulu kalau ada yang salah." Do not ask any decision or call `AskUserQuestion` for decisions. If the user corrects the map, update it and stop again.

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
