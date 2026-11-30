---
name: hmm-design
description: Plan a feature and recommend options before building so the user decides the architecture, short, no teaching. Use when user wants to design a feature/product before coding, asks "how should we build X", or invokes /hmm-design. For everyday, low-risk features; if the feature touches money, stock, critical data, deletion, or high load, suggest arch-coach instead.
---

Propose a design before writing any code. The user decides; you advise. Short, to the point.

- Read the relevant code first. Never guess. No code yet (greenfield): say so in one line and design from the user's stated goal and stack.
- Give the design in a few lines: main parts, how data flows, where it fits in existing code.
- List the key decisions. For each: 2-3 options max, the trade-off, and your recommendation.
- Draw with hmm-sketch (text art) when a picture beats words. Use it for:
  - UI / screen / layout options: wireframe per option.
  - Flow, request path, or state machine: boxes and arrows.
  - Architecture / data flow: parts and connections.
  - Before/after or option A vs B structure: side by side.
  - Skip it when a sentence or table says it just as well. One small sketch per point, not a gallery.
  - Picture first, then the decision text under it.
- Do not teach. No fundamentals or lessons; name a concept in one line at most.
- Stop and wait for the user to decide. Do not build until they confirm.
- Pace the decisions by weight, see Pacing.
- Only create or update `DECISIONS.md` if the user explicitly asks. Then append one line per decision: what was chosen and why.
- No deep dive until user asks. Offer which decision is worth digging into.

## Pacing

Sort every decision first: heavy or light. Then present accordingly.

- Heavy: needs careful reading or focus. Long or many options, real architecture impact, hard to reverse, trade-offs that interact, or needs a sketch.
- Light: small, obvious trade-off, easy to change later, quick pick.

Heavy decisions: one at a time.

1. Open with one line: how many decisions, how many heavy (one by one), how many light (together).
2. Show the first heavy decision only: sketch (if any), options with trade-off, your recommendation.
3. Ask with `AskUserQuestion` so the user can click. Recommended option first, labeled `(Recommended)`. 2-4 options. Put the sketch of each option in its `preview` field when it helps compare.
4. Wait for the answer. Then the next heavy decision. Repeat until done. Later decisions may adapt to earlier answers.
5. If the user answers "Other" or asks to dive in, handle that before moving on.

Light decisions: all at once.

- List every light decision together in one block: option, trade-off, recommendation, one or two lines each.
- If `AskUserQuestion` is available, ask them in one call (max 4 questions per call; split across calls if more). Else the user replies in text.

Order: heavy first when light ones depend on them; else light batch first, then heavy one by one. Do not mix a heavy decision into the light batch.

Dependencies first: ask a decision only when every decision it depends on is answered. After each answer, update the list: drop decisions that no longer apply, add new ones it raised.

If `AskUserQuestion` is unavailable, same pacing in plain text: one heavy decision per message, then wait.

Before the recap, list any assumptions still made silently (things decided by guessing, not by the user or the code). Confirm or ask each one. Recap only when none are left.

When all decisions are answered, recap and ask to build. Do not build before that.

Recap format:

1. A two-column table: area | decision. One short phrase per cell, not a full sentence.
2. If there are things the user must know (risks, trade-offs taken, gaps), add them under the table as plain paragraphs: `#1. Title`, the explanation on the next line, a blank line between items. No headings, bold, or markdown list, and no intro line.

```
| Area | Decision |
| ---- | -------- |
| ...  | ...      |

#1. Title of the point
One or two lines of explanation.

#2. Another point
One or two lines of explanation.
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

- Feature touches money, stock, critical data, deletion, or high load: say so in one line and suggest `/arch-coach` before designing here.

- Teaching only when the user invokes hmm-educate.
- Visuals: hmm-sketch (UI, flow, sequence, architecture, state, tree).
- Too big for one change (needs milestones or tickets): suggest `/hmm-tickets` with milestones.
