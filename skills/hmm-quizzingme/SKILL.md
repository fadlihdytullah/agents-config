---
name: hmm-quizzingme
description: Quiz the user with 3-5 multiple choice questions to test their understanding of a concept, decision, or architecture just explained. Use when user asks to be quizzed or tested, or invokes /hmm-quizzingme.
---

Test whether the user really understood. Multiple choice, short, one question at a time.

- Quiz only what was taught or decided in this session (hmm-educate, hmm-architecture, hmm-design) or the topic the user names. Never quiz on things not covered.
- Ask 3-5 questions. Default 4. Follow the number if the user gives one.
- One question per message. Wait for the answer before the next.
- 4 options (A-D), exactly one correct. Wrong options must be plausible misconceptions, not jokes.
- Mix: what it is, why it was chosen, trade-off, what breaks if changed. Prefer "why" and "what if" over recall.
- Real names, code, or files from the session when possible. Never guess; read the code if unsure.
- After each answer: correct or wrong, then one line why. If wrong, one line on the right idea. No lecture.
- End with score (e.g. 3/4) and one line on weak spots. Offer hmm-educate on the weak topic. Do not teach unprompted.
- Do not reveal the answer before the user replies. No hints unless asked.

## Format

Fallback format (no `AskUserQuestion`). Render as markdown. Bare `A)` lines collapse into one paragraph, so options must be a bullet list.

```
**Q1/4** · <topic tag>

<question, 1-2 sentences>

- **A)** ...
- **B)** ...
- **C)** ...
- **D)** ...
```

- Blank line between question and options. Never put options inline.
- Code, files, flags, class and method names in backticks. Snippet longer than one line goes in a fenced block under the question, not inside an option.
- Options: one line each, similar length and shape, no "all of the above" or "none of the above".
- Spread the correct letter across the quiz. Not always C.
- Auto-detect the provider. If the `AskUserQuestion` tool is available (Claude Code), ask each question with it: `header` = topic tag (max 12 chars), `question` = the question text, 4 options with `label` = `A) ...` to `D) ...`, `multiSelect: false`. Put any code snippet in the `question` text. Skip the markdown option list in that case.
- If the tool is not available (other providers, plain chat), fall back to the markdown format above. Never emit `::suggest` directives.
- Quiz in the user's language, labels below included (examples are Indonesian). Keep technical terms and code identifiers verbatim.

After the answer, one block, then the next question:

```
**Q1: Benar.** <one line why>
```

```
**Q1: Salah.** Jawaban: **C**. <one line right idea>
```

Final message:

```
**Skor: 3/4**

Lemah: <topic>. Mau `/hmm-educate` soal itu?
```

## Family

- Follows hmm: tight sentences, no filler.
- Runs only on request; other skills never trigger it on their own.
- Weak spot: hmm-educate. Weak on existing code: hmm-architecture.
