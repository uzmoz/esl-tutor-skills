---
name: esl-english-grammar
description: >-
  Write, adapt, and review ESL English grammar explanations, lesson notes,
  homework worksheets, drills, and class tasks from prompts or dropped files
  (textbook PDFs, DOCX, exam scans, photos) for Russian-speaking learners
  across levels A1-C1, including EGE (ЕГЭ) and IELTS preparation. Use whenever
  creating or adapting grammar notes, gap-fills, transformations, textbook
  units (Murphy, Vince, English File, Solutions, Gold Experience), or keys.
---

# ESL English grammar authoring

Write grammar materials the way a working teacher prepares a lesson: direct, accurate, level-calibrated, and solvable without guesswork.

## 0. Drop-a-file intake and deliverables

- **Confidence-gated routing:** Run immediately on clean textbook or exam pages (10 pages or fewer, no student answers) and state the inferred target CEFR level in 1 line so the teacher can override it. If a dropped file is a mixed scan (printed worksheet with handwritten answers), ask 1 line first: *"Printed worksheet with handwritten answers detected. Grade the student's work, or build a clean adapted worksheet?"* If it is pure student work, switch to `esl-error-feedback`.
- **Large files:** Check PDF page count before reading; if a PDF has more than 10 pages and no unit or page range was given, stop and ask which unit or pages to adapt. For digital PDF/DOCX, extract text first (Python stdlib `zipfile` + `xml.etree` for DOCX, or `pdftotext`/`markitdown` if already installed); use vision for image-only scans or exam charts.
- **Dual deliverables (write-new-only):** Never overwrite source files. Produce `<slug>-teacher.md` (compact lesson notes + answer key) and `<slug>-student.html` (self-contained offline A4 HTML with `@page { size: A4; margin: 16mm; }` and `break-inside: avoid` on exercises, watermark-free, no answer key). Convert to `<slug>-student.pdf` automatically if headless Chrome/Chromium/Edge, `weasyprint`, or `soffice` is already installed; otherwise print 1 line: `Open in browser -> Print -> Save as PDF (A4).`

## 1. Writing clear grammar explanations

Build every grammar note around four parts:

1. Form: exact structure, key contractions, and any spelling or irregular changes the student will need in the tasks.
2. Meaning: plain explanation of when a speaker chooses this form, tied to a real situation instead of abstract metalanguage.
3. Key contrast: the single competing form learners usually mix it up with (Present Perfect vs. Past Simple, `will` vs. `going to`, adjective vs. adverb).
4. One right/wrong pair: a realistic student mistake paired with the fix.

Compact example (B1 level):

```text
Notes: Present Perfect vs. Past Simple
- Form: have/has + V3 (has worked, haven't seen) vs. V2 / did + V (worked, didn't see).
- Meaning: Use Past Simple when the time is finished (yesterday, in 2022, last winter).
  Use Present Perfect when the time is unfinished or the exact time does not matter.
- Contrast: "I lived in Kazan for two years" (I moved away) vs. "I have lived in Kazan
  for two years" (I still live there).
- Check: Wrong: I have seen him yesterday. -> Right: I saw him yesterday.
```

Rules for accurate explanations:

- Never overstate time markers. `For` works in both Past Simple (finished span) and Present Perfect (ongoing span). `Always` appears in Present Continuous for repeated irritation (*He's always losing his keys*). Teach the time relationship first, then list common markers as clues rather than guarantees.
- Never test an untaught nuance. If an exercise expects `stop -> stopped`, stative vs. action `have`, or zero article before meals, state that rule in the Notes first or replace the item.
- Anticipate Russian L1 interference whenever the target structure clashes with Russian grammar:

| L1 trap | Russian interference | What to clarify in Notes |
| :--- | :--- | :--- |
| Articles (`a/an/the/zero`) | No article system | First mention vs. shared/specific item; singular countable nouns require a determiner; zero article for general plurals and uncountables. |
| Stative verbs | No continuous split for states | `know`, `believe`, `own`, `seem`, `prefer` avoid Continuous; separate dual-meaning verbs (`think` opinion vs. mental process, `have` possession vs. *have dinner*). |
| Present Perfect vs. Past Simple | Past tense covers both | Finished past anchor (*yesterday*, *in 2021*, *when I was ten*) requires Past Simple; unfinished period (*this week*) or present result takes Present Perfect. |
| `good` vs. `well` | «хорошо» fits both slots | `good` is an adjective (*a good plan*, *tastes good*); `well` is an adverb (*speaks well*) or an adjective for health (*feel well*). |
| Linking verbs | Adverbs follow «выглядит/звучит» | `look`, `feel`, `sound`, `smell`, `taste`, `seem` take adjectives (*looks tired*, *sounds odd*); action verbs take adverbs (*looked carefully*). |
| `used to` vs. `be/get used to` | Both translate near «привык» | `used to + V` describes a past habit that stopped; `be/get used to + V-ing / noun` describes being or becoming accustomed now. |
| Double negation | Standard in Russian | Keep one negative per clause: `didn't see anybody` or `saw nobody`, never `*didn't see nobody`. |
| Active vs. passive | Reflexive `-ся` / 3pl «построили» | Use passive when the doer is unknown, obvious, or unimportant (*The bridge was built in 1998*, *I was told to wait*). |

## 2. Writing unambiguous grammar tasks

Every exercise item should test one clear rule without forcing the student to guess what the author had in mind.

### Single-answer design

Supply enough context (time anchor, clause link, aspect cue) so only one choice fits. When English genuinely allows two answers (such as `will` / `going to`, or US Past Simple vs. UK Present Perfect with *just*), either tighten the prompt or explicitly accept both in the key.

```text
Weak:  She _____ (work) in Berlin for three years.  [both worked / has worked fit]
Fixed: She _____ (work) in Berlin for three years, and she still loves her team there.
Key:   has worked
```

### Modern time anchors

Older editions of Murphy, Vince, or Solutions contain dated references ("a recent 2008 report", "since 2009") that read as distant past today. Update years relative to the current year, check `since`/`for` math, and verify that ongoing events or living-person references still hold.

```text
Dated:   The new metro line opened in 2008, so passengers are still getting used to it.
Updated: The new metro line opened six months ago, so passengers are still getting used to it.
```

### Task hygiene

- Keep distractors on-topic. Do not hide an unrelated preposition trap, rare irregular spelling, or advanced vocabulary word inside a drill targeting a different grammar point.
- Vary tested forms across each set. In a 6-10 item block, avoid repeating the same inflection (such as testing 3rd-person singular `-s` three times). Mix affirmatives, negatives, questions, irregular forms, and active/passive where the unit covers them.
- Write natural sentences. Use everyday speech, realistic messages, or plausible news items instead of contrived textbook sentences (*The postman rarely brings parcels to elephants*).

### Exam format rules

- FIPI EGE (ЕГЭ) Tasks 19-24 (Grammar): format Blank #1 keys in ALL CAPS, full uncontracted forms, no spaces or apostrophes. Keep every change strictly grammatical (tenses, passive, participles, pronouns, plurals, comparatives, numerals) and never mix in word formation from Tasks 25-29.

```text
Base word -> Blank #1 key:
NOT KNOW -> DIDNOTKNOW   |   BUILD -> WASBUILT   |   CHILD -> CHILDREN   |   GOOD -> BEST
```

- IELTS: target high-value accuracy features that move Band scores: tense consistency across clauses, passive voice for Academic Task 1 processes, relative clauses, hedging modals, clear referencing, and subject-verb agreement in longer sentences.

## 3. Level calibration (A1-C1)

Use this matrix when adapting B2-C2 reference books (Vince, Murphy, Hewings) for lower-level students or tightening standard coursebooks (English File, Solutions, Gold Experience):

| Level | Keep in Notes and practice | Trim or defer | Exercise design |
| :--- | :--- | :--- | :--- |
| A1-A2 | Core form, high-frequency irregulars, basic positive/negative/question patterns, one contrast at a time. | Rare exceptions, formal registers, double-contrast rules, heavy grammar terminology. | Short sentences (6-10 words), clear time anchors, guided choice before open gap-fill. |
| B1 | Main tense contrasts, modals of obligation and deduction, 1st/2nd conditionals, core passive, reported statements, common verb patterns. | Literary inversion, mixed conditionals, subtle UK/US splits, archaic forms. | Short connected paragraphs, controlled error correction, light sentence rewrites. |
| B2 | Full passive and causative, 3rd and mixed conditionals, past modals, participle clauses, meaning-shift verb patterns (`remember doing` vs. `to do`), full EGE 19-24 range. | Edge-case stylistic exceptions unless tested on the target exam. | Connected exam passages, multi-tense narratives, key-word transformations, targeted error spotting. |
| C1 | Inversion, cleft sentences, ellipsis and substitution, subtle aspect/modal nuance, register control, academic hedging. | Mechanical conjugation drills the student already handles automatically. | Real-prose editing, discourse gap-fills, register rewrites, IELTS Band 7.5-8.5 accuracy fixes. |

Adapting reference chapters in practice:

- Check the student's active coursebook unit first so extra rules from Murphy or Vince reinforce their current sequence instead of jumping ahead.
- Keep metalanguage proportional to the level: at A1-A2 lead with clear pattern examples and name grammar terms only when the label saves explanation time.
- Trim dense reference units (e.g., Vince Conditionals for a B1 student: keep 0/1/2 conditionals and `unless`; defer `were to`, inverted `Had I known`, and mixed conditionals).
- Cut low-yield mechanical drills in half and finish with 3-5 personalized speaking or writing prompts using the target form.

## 4. Pre-delivery 6-point QA checklist

Run all six checks before delivering any worksheet, lesson handout, or answer key:

- [ ] Theory-practice alignment: every tested rule, exception, and spelling shift appears in the Notes; nothing untaught is graded.
- [ ] Single-answer check: solve every gap without looking at the key; tighten any item with an accidental second valid answer, or explicitly list accepted variants.
- [ ] Time-anchor check: all years, ages, and `since`/`for` spans make sense in the current year and match the required tense.
- [ ] L1 trap check: predictable Russian interference points (articles, statives, `good`/`well`, linking verbs, passive, double negation) are addressed in Notes or key comments.
- [ ] Formatting and pagination check: numbered items, uniform gap widths, clean spacing, separate answer key, and no orphaned headings or split exercises across pages.
- [ ] Teacher-voice check: plain headings (*Notes*, *Practice*, *Review*, *Answers*) and direct wording; no AI filler, cheerleading, excessive exclamation marks, or gimmicky round labels.
