# Changelog

All notable changes to `esl-tutor-skills` are documented here.

## 1.1.0 (2026-12-18)

Added a drop-a-file workflow so teachers can upload a student's homework or a textbook page with minimal prompting and get ready-to-use files back.

### Added
- **Confidence-gated file routing** in both skills. Clear student work (essays, transcripts, handwritten photos, typed homework) runs `esl-error-feedback` right away, and clean textbook or exam pages (10 pages or fewer) run `esl-english-grammar` right away. Both state the inferred CEFR level in 1 line so you can override it.
- **One-line disambiguation for tricky files.** When a scan has both printed exercises and handwritten answers, the agent asks one short question before running (grade the student's work, or build a clean worksheet) instead of guessing wrong.
- **Large-PDF and handwriting guardrails.** PDFs over 10 pages stop and ask for a unit or page range before reading so they do not blow through context. Unclear handwriting is marked as `[unclear: ...]` and never graded as an error.
- **Dual deliverables with zero required installs.** Full reviews and grammar worksheets now output a compact teacher file (`<slug>-teacher.md`) and a separate student file (`<slug>-student.html`) formatted for A4 printing with `@page` CSS and no answer keys. If Chrome, Chromium, Edge, WeasyPrint, or LibreOffice is already installed, the agent converts the HTML to `<slug>-student.pdf` automatically; otherwise it falls back to browser Print -> Save as PDF. Short A1-A2 feedback stays as paste-ready Markdown in chat.
- **README "Drop a file" guide** explaining how file drops behave and updating exact skill line counts (72 and 127 lines).

### Changed
- Tightened YAML `description` fields in both `SKILL.md` files so Antigravity, Claude Code, Cursor, and Codex trigger the right skill on dropped PDFs, DOCX files, photos, and scans without adding a third router skill.

## 1.0.0 (2026-12-18)

Initial public release of the two-skill pack for tutoring Russian-speaking ESL/EFL learners (CEFR A1-C1, IELTS, and Russian EGE).

### Added
- `skills/esl-error-feedback/SKILL.md`: error triage (top 2-3 patterns), cause and recurrence tracking (`1x`, `2x`, `3x+`), CEFR/IELTS and FIPI EGE rubrics, no-rewrite metalinguistic hints, 3-lesson spiral plans, 5-minute warm-ups, and a paste-ready Markdown error log.
- `skills/esl-english-grammar/SKILL.md`: 4-part grammar notes, 8 Russian L1 trap tables, single-answer task rules, current time anchors, FIPI EGE (Tasks 19-24) and IELTS notes, A1-C1 calibration matrix, and a 6-point QA checklist.
- `README.md` with quick install commands, a B1 Russian-L1 before/after example, and MIT `LICENSE`.
