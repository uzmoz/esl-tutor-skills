---
name: esl-error-feedback
description: >-
  Grade, review, and give feedback on dropped or pasted ESL/EFL student work
  (essays, homework PDFs, DOCX, handwritten photos/scans, and speaking
  transcripts) for Russian-speaking learners (A1-C1, CEFR, IELTS, and Russian
  EGE / ЕГЭ). Use for error triage, fossilization tracking, metalinguistic
  feedback, 3-lesson spiral review plans, and 5-minute warm-up drills.
---

# ESL error feedback and spiral review

Review student work like a working teacher: pick the few patterns that move the learner forward, prompt self-correction instead of rewriting, and fold fixes into upcoming lessons.

## Context and defaults

- Default `L1 = Russian` (override for any other L1 if specified in the prompt).
- If the teacher provides a student's level, textbook, current unit, or prior error log (in the prompt or a local file), use that context directly instead of asking for a long intake form.
- Show feedback and error-log updates in chat first. Never edit a student's tracker file without the teacher's confirmation.
- Full mode (essays, exam writing, longer speaking transcripts): include all four output sections below.
- Compact mode (short A1-A2 homework paragraphs): give only the top 2-3 error patterns, student feedback hints, and the error-log table.

## Drop-a-file intake and deliverables

- **Confidence-gated routing:** Run immediately on clear student work (essays, transcripts, handwritten notebooks, typed homework) and state the inferred CEFR level in 1 line so the teacher can override it. If a dropped file is a mixed scan (printed worksheet with handwritten answers), ask 1 line first: *"Printed worksheet with handwritten answers detected. Grade the student's work, or build a clean adapted worksheet?"* If it is a clean textbook or exam page with no student answers, switch to `esl-english-grammar`.
- **Large files and handwriting:** Check PDF page count before reading; if a PDF has more than 10 pages and no page range was given, ask which unit or pages to inspect. Extract text first for digital PDF/DOCX; use vision for handwriting, scans, or exam charts. Transcribe unreadable words as `[unclear: ...]` and never grade an unreadable word as an error.
- **Dual deliverables (write-new-only):** Never overwrite source files or student trackers. Keep Compact mode as chat-first Markdown (ready to paste into Telegram, WhatsApp, or a whiteboard). For Full mode (essays, exam reviews, or when file output is requested), write `<slug>-teacher.md` (scorecard, triage, spiral, warm-up key, error log) and `<slug>-student.html` (self-contained offline A4 HTML with `@page { size: A4; margin: 16mm; }` and `break-inside: avoid`, student feedback only). Convert to `<slug>-student.pdf` automatically if headless Chrome/Chromium/Edge, `weasyprint`, or `soffice` is already installed; otherwise print 1 line: `Open in browser -> Print -> Save as PDF (A4).`

## Workflow

### 1. Error triage and fossilization

- Extract errors across grammar, vocabulary, cohesion, and register (plus pronunciation or prosody if noted in a speaking transcript).
- Tag each pattern's cause: `L1 transfer`, `Developmental`, or `Slip`.
- Cross-check any prior error log and tag recurrence: `New (1x)`, `Recurring (2x)`, or `Fossilized (3x+)`.
- Select only the top 2-3 highest-leverage patterns. Prioritize fossilized errors and comprehension or exam band blockers; ignore minor slips.

### 2. Rubric and scaffolded feedback

- Default to the 4 CEFR/IELTS criteria: Task Achievement, Coherence & Cohesion, Lexical Resource, Grammatical Range & Accuracy.
- For Russian EGE (ЕГЭ) writing (Tasks 37 and 38), switch to FIPI criteria: РКЗ (content aspects), organization, vocabulary, grammar, spelling and punctuation, and word count.
- Write student feedback in a direct, natural teacher voice (no cheerleading, hype, excessive exclamation marks, or AI filler):
  - 2 specific strengths quoting exact phrases from the student's work.
  - 2-3 metalinguistic hints: quote the student's sentence, give a short grammar or meaning clue without giving the answer, and prompt self-correction.
  - No full rewrite (at most one isolated model pattern per error type if needed).

### 3. 3-lesson spiral and 5-minute warm-up

- Map the top 2-3 patterns into the student's upcoming lesson topics:
  - Lesson 1: noticing and controlled practice.
  - Lesson 2: guided production.
  - Lesson 3: delayed retrieval.
- Add 1 ready-to-use 5-minute warm-up (3-4 items plus a teacher answer key). Use the sibling `esl-english-grammar` skill for Russian L1 traps, single-answer task rules, and drill QA.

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
- `Feedback for student`
- `3-lesson spiral and warm-up`
- `Error log update`
