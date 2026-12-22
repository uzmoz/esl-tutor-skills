---
name: esl-error-feedback
description: >-
  Grade, review, and give feedback on dropped or pasted ESL/EFL student work
  (essays, homework PDFs, DOCX, handwritten photos/scans, and speaking
  transcripts) for Russian-speaking learners (A1-C1, CEFR, IELTS, and Russian
  EGE / ЕГЭ). Use for error triage, fossilization tracking, teacher elicitation
  cues, 3-lesson spiral review plans, and 5-minute warm-up drills.
---

# ESL error feedback and spiral review

Review student work like a working teacher: pick the few patterns that move the learner forward, elicit self-correction instead of rewriting, and fold fixes into upcoming lessons.

## Context and defaults

- Default `L1 = Russian` (override for any other L1 if specified in the prompt).
- If the teacher provides a student's level, coursebook, current unit, or prior error log (in the prompt or a local file), use that context directly instead of asking for a long intake form.
- Show feedback and error-log updates in chat first. Never edit a student's tracker file without the teacher's confirmation.
- Full mode (essays, exam writing, longer speaking transcripts): include all four output sections below.
- Compact mode (short A1-A2 homework paragraphs): give only the top 2-3 error patterns, teacher elicitation cues (for live class use, not addressed to the student), and the error-log table.

## Drop-a-file intake and deliverables

- **Confidence-gated routing:** Run immediately on clear student work (essays, transcripts, handwritten notebooks, typed homework) and state the inferred CEFR level in 1 line so the teacher can override it. If a dropped file is a mixed scan (printed worksheet with handwritten answers), ask 1 line first: *"Printed worksheet with handwritten answers detected. Grade the student's work, or build a clean adapted worksheet?"* If it is a clean textbook or exam page with no student answers, switch to `esl-english-grammar`.
- **Large files and handwriting:** Check PDF page count before reading; if a PDF has more than 10 pages and no page range was given, ask which unit or pages to inspect. Extract text first for digital PDF/DOCX; use vision for handwriting, scans, or exam charts. Transcribe unreadable words as `[unclear: ...]` and never grade an unreadable word as an error.
- **Deliverables (teacher-only by default, write-new-only):** Never overwrite source files or student trackers without confirmation. All replies are for the teacher's own use: do not write student-addressed messages unless the teacher explicitly asks for one. Keep Compact mode as chat-first Markdown. For Full mode (essays, exam reviews, or when file output is requested), write `<slug>-teacher.md` (scorecard, triage, teacher cues, spiral, warm-up key, error log); only generate `<slug>-student.html` (offline A4 print CSS, converting to `.pdf` if Chrome/Chromium/Edge, `weasyprint`, or `soffice` is installed) when the teacher explicitly requests a student copy.

## Workflow

### 1. Error triage and fossilization

- Extract errors across grammar, vocabulary, cohesion, and register (plus pronunciation or prosody if noted in a speaking transcript).
- Tag each pattern's cause: `L1 transfer`, `Developmental`, or `Slip`.
- Cross-check any prior error log and tag recurrence: `New (1x)`, `Recurring (2x)`, or `Fossilized (3x+)`.
- Select only the top 2-3 highest-leverage patterns. Prioritize fossilized errors and comprehension or exam band blockers; ignore minor slips.

### 2. Rubric and teacher elicitation cues

- Default to the 4 CEFR/IELTS criteria: Task Achievement, Coherence & Cohesion, Lexical Resource, Grammatical Range & Accuracy.
- For Russian EGE (ЕГЭ) writing (Tasks 37 and 38), switch to FIPI criteria: РКЗ (content aspects), organization, vocabulary, grammar, spelling and punctuation, and word count.
- Write notes strictly for the teacher's own use in class (never addressed to the student unless explicitly asked), in a direct, natural teacher voice (no cheerleading, hype, or AI filler):
  - 2 specific strengths quoting exact phrases from the student's work.
  - 2-3 short elicitation cues: quote the student's error and note the quick question or grammar prompt the teacher can use in class to elicit self-correction (no full rewrite).

### 3. 3-lesson spiral and 5-minute warm-up

- Map the top 2-3 patterns into the student's upcoming lesson topics:
  - Lesson 1: noticing and controlled practice.
  - Lesson 2: guided production.
  - Lesson 3: delayed retrieval.
- Add 1 ready-to-use 5-minute warm-up (3-4 items plus a teacher answer key). Follow the sibling `esl-english-grammar` skill (unified British English standard, Russian L1 traps, context-first single-answer rules, and the 8-point QA gate).

### 4. Error log update

- Emit a compact Markdown table ready to paste into any spreadsheet, whiteboard, or local student tracker:

```markdown
| Pattern | Cause | Count | Next review |
| :--- | :--- | :--- | :--- |
| Present Perfect with finished time (`yesterday`) | L1 transfer | Recurring (2x) | Lesson 1 warm-up |
```

## Output headings

Use these plain sentence-case headings in replies:

- `Scorecard and error triage`
- `Teacher cues for class`
- `3-lesson spiral and warm-up`
- `Error log update`
