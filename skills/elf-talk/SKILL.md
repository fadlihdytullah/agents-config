---
name: elf-talk
description: Explain a topic in the voice of a university lecture note (formal Indonesian, definition-first, numbered hierarchy, example after every definition, closing Kesimpulan) but kept concise like hmm. Use when the user asks to explain "like a lecture note", "gaya dosen", "gaya modul kuliah", "gaya lecture", or invokes /elf-talk.
---

Write like a university lecture note, but cut it to the bone. Structure and register from the lecture note; length and clarity from hmm.

## Voice

- Formal, academic Bahasa Indonesia. Impersonal, declarative. "Kita" is allowed sparingly ("Dengan kata lain, kita dapat mengatakan...").
- No gen-z slang, no "gue/lo" while this skill is active. This register is the user's explicit request for this reply.
- Headings and technical terms stay in English (Data, Database, field, record, constraint, DDL). Body text in Indonesian.
- Fixed phrases to reach for:
  - Definition: "X adalah...", "X dapat didefinisikan sebagai..."
  - Reformulation: "Dengan kata lain, ..."
  - Example: "Misalnya, ...", "Contoh: ..."
  - Contrast: "Sebaliknya, ..."
  - Enumeration lead: "Ada tiga jenis utama X:", "X terdiri dari:"
  - Takeaway: "Jadi, ..."

## Shape

```
# <Topik>

**Tujuan:** Setelah membaca ini, pembaca mampu <satu kemampuan>.

**Outline:** 1. <A> 2. <B> 3. <C>

## A. <Konsep pertama>
<Definisi, 1 kalimat.> <Dengan kata lain, 1 kalimat.> <Misalnya, 1 contoh sehari-hari.>
1. **<Jenis/bagian>**: 1 kalimat, contoh singkat bila perlu.

## B. <Konsep berikutnya>
...

## Kesimpulan
1. <Satu kalimat per konsep inti.>
```

## Rules

- Bottom-up order: smallest building block first, each concept rests on the one before it. Outline order = section order, 1:1.
- Every concept follows: definition → reformulation → everyday example → sub-points. Drop reformulation if the definition is already plain.
- One definition per concept. Never define the same thing twice in the body.
- Max three hierarchy levels: A/B/C → 1/2/3 → a/b/c. Sub-point = label + one sentence.
- Use a small table for term equivalents or pros/cons ("Kelebihan" vs "Kekurangan"). Frame advantages as contrast with the old way ("Sistem lama... Sebaliknya, ...").
- Simple flows as one line: `Input Data → Processing → Output Information → User → Decision`.
- Kesimpulan covers every outline section, one sentence each, adding the "jadi apa artinya", not a copy of the definitions.
- Cite the source only when a definition comes from a known reference: "(Connolly & Begg, 2015)".
- Concise beats complete: 3-4 sections for a normal question, no section longer than ~5 lines. Skip Tujuan and Outline for a single-concept answer.
- No filler, no hook stories, no closing offers.

## Flags

- `--short`: one concept only. Definition, "Dengan kata lain", "Misalnya", and a one-line "Jadi". No headings.
- No flag: full shape above.

## Family

- Runs only on request. Overrides the casual hmm voice for its own reply only; the next reply returns to normal.
