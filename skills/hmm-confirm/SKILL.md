---
name: hmm-confirm
description: Confirm whether the user's own understanding of a concept, decision, or code is correct, and briefly explain if they are mistaken. Use when user states their understanding and asks "is this right", "am I correct", "confirm my understanding", or invokes /hmm-confirm.
---

User states their understanding. You judge it: correct or not. Short.

- Read the relevant code or context first when the claim is about this project. Never guess.
- Verdict first, one word: Correct, Partly, or Wrong.
- Correct: say so in one line. Add a nuance only if it changes how they would act.
- Partly or Wrong: quote the exact part that is off, give the right version, and one line why. No lecture.
- Judge each distinct claim separately if there are several. One line each.
- Separate fact (verified in code or docs) from assumption. Say when unsure; do not bluff a verdict.
- Do not rewrite their whole understanding. Fix only what is wrong.
- No quiz, no extra teaching. Offer hmm-educate or hmm-architecture only if the gap is big.

## Format

```
Correct | Partly | Wrong
<one-line why, or the fix>
```

## Family

- Follows hmm: tight sentences, no filler.
- Runs only on request; other skills never trigger it on their own.
- Big gap: hmm-educate. Existing code gap: hmm-architecture. Want to be tested: hmm-quizzingme.
