---
name: hmm-design
description: Make the technical decisions for a feature, one by one, before building so the user decides the architecture, short, no teaching. Continues from a hmm-design-review map when one exists, or starts directly for a new or existing use case. Adds break tests and an agent spec when a mistake would be costly (money, stock, critical data, deletion, high load). Use when user wants to design or decide how to build a feature before coding, asks "how should we build X", says to continue decisions after a review, or invokes /hmm-design.
---

Propose a design before writing any code. The user decides; you advise. Short, to the point. Reply in the user's language.

- Load the user's profile skill (`about-me`) first if it exists and is not loaded yet.
- Read the relevant code first. Never guess. No code yet (greenfield): say so in one line and design from the user's stated goal and stack.
- Open the design with a short structure:
  - Opening blockquote: `> **Overview.** <1-2 lines: who uses it / invariant (if no review map yet), main parts, how data flows, where it fits in existing code.>`
  - `### Pacing` (or one crisp line): how many decisions, how many heavy (one by one), how many light (together).
- List the key decisions. For each: 2-3 options max, the trade-off, your recommendation, and when that choice stops fitting (the signal to move up or switch).
- Draw with hmm-sketch (text art) when a picture beats words. Use it for:
  - UI / screen / layout options: wireframe per option.
  - Flow, request path, or state machine: boxes and arrows.
  - Architecture / data flow: parts and connections.
  - Before/after or option A vs B structure: side by side.
  - Skip it when a sentence or table says it just as well. One small sketch per point, not a gallery.
  - Picture first, then the decision text under it.
- Do not teach. No fundamentals or lessons; name a concept in one line at most.
- Name concepts and patterns by their standard English term, never only a translation; the first time, add a 3-5 word plain explanation in parentheses.
- Stop and wait for the user to decide. Do not build until they confirm.
- Pace the decisions by weight, see Pacing.
- Only create or update `DECISIONS.md` if the user explicitly asks. Then append one line per decision: what was chosen and why.
- No deep dive until user asks. Offer which decision is worth digging into.

## Starting point

- A map from `/hmm-design-review` or a `/hmm-discuss` wrap-up exists in this conversation: reuse it. Skip the business questions and its findings; start Pacing from its "Keputusan ke depan" list, updating it if the user corrected anything.
- No map: design directly as above. If the user seems to want the whole picture first, suggest `/hmm-design-review` in one line, then continue unless they switch.

## Production layer (high-risk features)

Turn on when a mistake is costly: money, stock or quota, critical data or reports, deletion, auth, or high load. Say in one line that it is on and why. Skip it for low-risk features. Use `../hmm-design-review/references/production-practices.md` for pattern names, the checklist and break-test ideas.

- No map from hmm-design-review or hmm-discuss: ask at most 4 business questions that change the design (peak load, rules that must never break, tolerance for late/wrong/lost data, deadline, cost), skipping what is already answered; state the invariant in one line before the first decision.
- Recommend the simplest option that holds, plus the signal for when to move up a level. No microservices, Kafka or Kubernetes without numbers that justify them. Never invent capacity numbers; measure or mark as assumption.
- Add to the recap:
  - **Break tests:** 2-3 "break it and measure" experiments with a pass criterion. Local or staging only, never production.
  - **Spec for the agent:** acceptance criteria and what must never happen, ready to hand to an AI agent.

## Pacing

Sort every decision first: heavy or light. Then present accordingly.

- Heavy: needs careful reading or focus. Long or many options, real architecture impact, hard to reverse, trade-offs that interact, or needs a sketch.
- Light: small, obvious trade-off, easy to change later, quick pick.

Heavy decisions: one at a time.

1. Open with the overview blockquote and one line on pacing: how many decisions, how many heavy (one by one), how many light (together).
2. Show the first heavy decision only: sketch (if any), an options table (`Option | Pros | Cons`), and `**Recommendation:** <pick> — <when it stops fitting / signal to move up>.`.
3. Ask with the host's clickable question tool so the user can click: `AskUserQuestion` (Claude Code), `AskQuestion` (Antigravity, Cursor), or whatever equivalent the host exposes. Check your tool list; do not skip it just because the name differs. Recommended option first, labeled `(Recommended)`. 2-4 options. Put the sketch of each option in its `preview` field when the tool has one; else put it in the option description or show it above the question.
4. Wait for the answer. Then the next heavy decision. Repeat until done. Later decisions may adapt to earlier answers.
5. If the user answers "Other" or asks to dive in, handle that before moving on.

Light decisions: all at once.

- Present every light decision together in one table (`Decision | Options & trade-offs | Recommendation`), one short phrase per cell.
- If a clickable question tool is available, ask them in one call (max 4 questions per call; split across calls if more). Else the user replies in text.

Order: heavy first when light ones depend on them; else light batch first, then heavy one by one. Do not mix a heavy decision into the light batch.

Dependencies first: ask a decision only when every decision it depends on is answered. After each answer, update the list: drop decisions that no longer apply, add new ones it raised.

If no clickable question tool exists in the host, same pacing in plain text: one heavy decision per message, then wait.

Before the recap, list any assumptions still made silently (things decided by guessing, not by the user or the code). Confirm or ask each one. Recap only when none are left.

When all decisions are answered, recap and ask to build. Do not build before that.

Recap format:

1. **Opening blockquote:** `> **Ready to build.** <1-2 lines summarizing the goal, scope, and phases if any.>`
2. **`### Assumptions`** (only if needed): short bullets for assumptions being carried into the build.
3. **`### Decisions`:** a two-column table `Area | Decision`. One short phrase per cell, not a full sentence.
4. **`### Proof of done`:** 2-3 crisp `- [ ]` checks so the user can verify the AI's work from evidence (behavior, tests, or failure modes) without reading all the code.
5. **`### Risks & notes`** (only when there are risks, trade-offs, or gaps): numbered list with bold titles (`1. **Title.** One or two lines of explanation.`).
6. **Production layer** (when active): `### Break tests` and `### Spec for the agent` as short bullets.
7. End with one short build confirmation question.

```markdown
> **Ready to build.** <Summary of what we're building and scope/phases.>

### Decisions
| Area | Decision |
| ---- | -------- |
| ...  | ...      |

### Proof of done
- [ ] ...
- [ ] ...

### Risks & notes
1. **Title of the point.** One or two lines of explanation.
2. **Another point.** One or two lines of explanation.

Lanjut bangun?
```

## Flags

- `--high`: high-level overview. Same flow, lighter on detail.
  - Describe what each part does and why, in plain words. Skip file paths, function names, schemas, and library internals unless the decision hinges on them.
  - Keep the substance: main parts, how they connect, the key decisions with trade-off and recommendation. User must still fully grasp what is being decided.
  - Keep the real technical terms. Pair each with a short plain explanation (3-5 words) the first time it appears, so the user learns the word and its meaning together.
  - Frame options by outcome (effort, risk, flexibility, cost), not by implementation mechanics.
  - Sketch, if any, stays at box-and-arrow level.
  - Technical detail only when user asks to dive in.
- No flag: default technical design above.

## Family

- Teaching only when the user invokes hmm-mentor. A concept blocks a decision: name it in one line and suggest `/hmm-mentor`.
- Whole picture or review of what exists, before deciding: `/hmm-design-review`.
- Visuals: hmm-sketch (UI, flow, sequence, architecture, state, tree).
- Too big for one change (needs milestones or tickets): suggest splitting it into Yappo tickets (`/tickets`, an Epic with stories) or hand it to Aerith.
