# esl-tutor-skills

Agent skills for ESL/EFL English tutoring, built for Russian-speaking learners across CEFR A1-C1, OGE, EGE (ЕГЭ), and IELTS. They handle teacher-first homework review, fossilization tracking, spiral lesson plans, and original British English grammar worksheets backed by on-demand reference modules.

## What's inside

| Skill | File | What it does |
| :--- | :--- | :--- |
| `esl-error-feedback` | [skills/esl-error-feedback/SKILL.md](skills/esl-error-feedback/SKILL.md) | Triages writing or speaking errors by cause and recurrence (`1x / 2x / 3x+`), writes teacher-only elicitation cues for class (or a student copy on explicit request), builds a 3-lesson spiral and 5-minute warm-up, and outputs a paste-ready Markdown error log. |
| `esl-english-grammar` | [skills/esl-english-grammar/SKILL.md](skills/esl-english-grammar/SKILL.md) | Authors original grammar notes, context-locked single-answer drills, FIPI OGE/EGE and IELTS accuracy tasks under one unified British English standard, runs an 8-point QA gate, and loads 3 on-demand reference modules (`references/`). |

### Reference modules (`skills/esl-english-grammar/references/`)

Loaded on demand only when a lesson touches that topic, keeping base context light:
- `tenses_and_aspect.md` (tenses, aspect, time markers, state vs. action verbs, narrative logic)
- `clauses_modals_and_structures.md` (conditionals, modals, passive/causative, verb patterns, articles, quantifiers, relative clauses, C1 structures)
- `russian_l1_and_exam_standards.md` (24-item Russian L1 interference catalogue, FIPI OGE/EGE and IELTS GRA specifications, pedagogical crosswalks)

## Quick install

Clone this repository, then copy the `skills/` folders into your agent's skills directory:

```bash
# Antigravity
cp -r skills/esl-error-feedback skills/esl-english-grammar ~/.gemini/config/skills/

# Claude Code
cp -r skills/esl-error-feedback skills/esl-english-grammar ~/.claude/skills/

# Cursor (project-level)
cp -r skills/esl-error-feedback skills/esl-english-grammar .cursor/skills/

# Codex
cp -r skills/esl-error-feedback skills/esl-english-grammar ~/.codex/skills/
```

Both skills are plain Markdown (`SKILL.md`) with YAML frontmatter and work in any tool that loads agent skills.

## Drop a file

You can drop a PDF, DOCX, photo, or text file with minimal prompting:

- **Clear student work** (essay, handwritten photo, transcript) runs `esl-error-feedback` immediately and states the inferred CEFR level in 1 line. Replies are written strictly for the teacher by default (`Teacher cues for class` + `<slug>-teacher.md` in Full mode); a student-facing `<slug>-student.html` / `.pdf` is generated only when explicitly requested.
- **Clear textbook or exam page** (10 pages or fewer) runs `esl-english-grammar` immediately and writes `<slug>-teacher.md` (notes + key) plus `<slug>-student.html` / `.pdf` (clean A4 worksheet, no answer key).
- **Mixed scan** (printed worksheet with handwritten answers) or **PDF over 10 pages** triggers one 1-line question before running so you do not waste a turn.

## Example output

Given a short B1 paragraph from a Russian-speaking student (assuming a prior log already recorded 2 instances of stative verbs in Continuous and 1 instance of Present Perfect with a finished time):

> Last weekend I have visited my grandmother in Tula and we cooked borscht together. She always cooks very good, so I ate too much. I am knowing her recipes since childhood, but my soup never tastes the same.

`esl-error-feedback` returns compact triage, teacher elicitation cues for class, and a paste-ready log:

```markdown
### Scorecard and error triage
- Focus patterns (top 3):
  1. State verb `know` in Continuous (`am knowing ... since childhood`) | Cause: L1 transfer | Fossilized (3x+)
  2. Present Perfect with finished time (`Last weekend I have visited`) | Cause: L1 transfer | Recurring (2x)
  3. Adjective `good` instead of adverb `well` (`cooks very good`) | Cause: L1 transfer | New (1x)

### Teacher cues for class
Strengths to point out:
- Clear past narration in "we cooked borscht together".
- Natural verb choice in "never tastes the same".

Elicitation prompts:
1. "Last weekend I have visited my grandmother..." -> Ask whether "last weekend" is finished or still open, and elicit Past Simple.
2. "She always cooks very good" -> Ask whether "good" describes the food or how she cooks, and elicit the adverb "well".
3. "I am knowing her recipes since childhood" -> Remind that "know" is a state verb (no -ing) and elicit Present Perfect Simple with "since".

### Error log update
| Pattern | Cause | Count | Next review |
| :--- | :--- | :--- | :--- |
| State verb `know` in Continuous | L1 transfer | Fossilized (3x+) | Lesson 1 warm-up |
| Present Perfect with finished time (`last weekend`) | L1 transfer | Recurring (2x) | Lesson 1 warm-up |
| `good` instead of `well` after action verb | L1 transfer | New (1x) | Lesson 2 practice |
```

## Copyright and original content notice

All grammar explanations, pedagogical rules, example sentences, error catalogues, and prompts in this repository are **original works** written for ESL/EFL instruction. No copyrighted textbook pages, publisher exercises, scans, audio, or redistributed coursebooks are included in this repository. Any mention of examination frameworks (CEFR, IELTS, FIPI OGE/EGE) or published grammar reference works is strictly bibliographic and nominative to describe alignment with standard British English pedagogical conventions; this project is independent and is not affiliated with, sponsored by, or endorsed by any publisher or examination board.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
