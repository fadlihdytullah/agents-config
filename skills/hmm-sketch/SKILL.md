---
name: hmm-sketch
description: Draw a UI design, layout, flow, diagram, or architecture as plain-text art (box-drawing characters) right in the chat, built from the current context or what the user asked. Use when user asks to sketch, draw, visualize, mock up, wireframe, or "show me" something in text, or invokes /hmm-sketch.
---

Draw it in text. Picture first, words after.

## What to draw

- Subject: what the user names. If they name nothing, sketch the most recent thing discussed (a feature, flow, screen, decision, code path).
- Read the relevant code or context first when it is about this project. Draw what is real, not guessed. Mark guesses with `?`.
- Pick the form that fits:
  - UI / screen / component: wireframe with real labels, controls, and states.
  - Flow / process / user journey: boxes and arrows, top to bottom or left to right.
  - Sequence / request path: columns per actor, arrows between them.
  - Architecture / data: boxes per part, arrows for calls or data.
  - State machine: states in boxes, arrows labeled with the event.
  - Tree / hierarchy: indented `├──` `└──` lines.
  - Compare / before-after: two sketches side by side or stacked.

## How to draw

- One fenced code block, no language tag, so spacing holds.
- Box-drawing: `┌ ┐ └ ┘ ─ │ ├ ┤ ┬ ┴ ┼`. Rounded `╭ ╮ ╰ ╯` for soft or secondary parts. Double `═ ║` for the focus or main container.
- Arrows: `→ ← ↑ ↓ ↔ ↕ ⇄ ▶ ◀ ▼ ▲`. Label an arrow on or next to its line.
- UI glyphs: `(●)` `( )` radio, `[x]` `[ ]` checkbox, `[ Button ]`, `[____]` input, `▾` dropdown, `──●────` slider, `(~)` icon, `…` truncated text.
- Annotate inline with `← note` at the right edge: sizes, states, emphasis (bold, dim, active). Keep notes to a few words.
- Use real content from context (real names, labels, copy), not lorem ipsum.
- Keep every line the same width inside a box. Count characters; right borders must align. Avoid emoji and wide glyphs inside boxes; they break alignment.
- Max about 80 columns wide. Split into several small sketches over one huge one.
- Simple beats complete. Show only what matters for the point being made.

## After the sketch

- At most 1-3 short lines: what it shows, or the one open question.
- Offer one follow-up only if useful: another state, a zoom-in on one part, or an alternative layout.

## Family

- Follows hmm: tight sentences, no filler.
- Planning options: hmm-design can call this to show each option. Explaining code: hmm-architecture can call this for the flow.
- Need a real image or file instead: diagram-design or hmm-gen-image.
