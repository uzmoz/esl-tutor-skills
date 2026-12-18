# esl-tutor-skills

Agent skills for ESL/EFL English tutoring, built for Russian-speaking learners across CEFR A1-C1, IELTS, and Russian EGE (ЕГЭ). They handle writing and speaking error feedback, fossilization tracking, spiral review plans, and unambiguous grammar worksheets.

## What's inside

| Skill | File | What it does |
| :--- | :--- | :--- |
| `esl-error-feedback` | [skills/esl-error-feedback/SKILL.md](skills/esl-error-feedback/SKILL.md) | Triages writing or speaking errors by cause and recurrence, gives metalinguistic hints without rewriting the student's text, builds a 3-lesson spiral and 5-minute warm-up, and outputs a paste-ready Markdown error log. |
| `esl-english-grammar` | [skills/esl-english-grammar/SKILL.md](skills/esl-english-grammar/SKILL.md) | Writes 4-part grammar notes, Russian L1 trap tables, single-answer gap-fills with current time anchors, FIPI EGE (Tasks 19-24) and IELTS accuracy drills, and runs a 6-point QA check. |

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

- **Clear student work** (essay, handwritten photo, transcript) runs `esl-error-feedback` immediately and states the inferred CEFR level in 1 line. Short A1-A2 homework stays as paste-ready Markdown in chat; full essays and exam reviews write `<slug>-teacher.md` and `<slug>-student.html` (auto-converted to `.pdf` if Chrome, Edge, WeasyPrint, or LibreOffice is already installed).
- **Clear textbook or exam page** (10 pages or fewer) runs `esl-english-grammar` immediately and writes `<slug>-teacher.md` (notes + key) plus `<slug>-student.html` / `.pdf` (clean A4 worksheet, no answer key).
- **Mixed scan** (printed worksheet with handwritten answers) or **PDF over 10 pages** triggers one 1-line question before running so you do not waste a turn.

## Example output

Given a short B1 paragraph from a Russian-speaking student (assuming a prior log already recorded 2 instances of stative verbs in Continuous and 1 instance of Present Perfect with a finished time):

> Last weekend I have visited my grandmother in Tula and we cooked borscht together. She always cooks very good, so I ate too much. I am knowing her recipes since childhood, but my soup never tastes the same.

`esl-error-feedback` returns compact triage, no-rewrite self-correction hints, and a paste-ready log:

```markdown
### Scorecard and error triage
- Focus patterns (top 3):
  1. Stative verb `know` in Continuous (`am knowing ... since childhood`) | Cause: L1 transfer | Fossilized (3x+)
  2. Present Perfect with finished time (`Last weekend I have visited`) | Cause: L1 transfer | Recurring (2x)
  3. Adjective `good` instead of adverb `well` (`cooks very good`) | Cause: L1 transfer | New (1x)

### Feedback for student
What worked well:
- Clear past narration in "we cooked borscht together".
- Natural verb choice in "never tastes the same".

Things to fix yourself:
1. "Last weekend I have visited my grandmother..." -> `Last weekend` is a finished time. Which tense do we use with finished past times?
2. "She always cooks very good" -> `Good` describes a noun; here you are describing how she cooks. What is the adverb form?
3. "I am knowing her recipes since childhood" -> `Know` is a stative verb (no `-ing`), and `since childhood` connects past to now. Which tense fits an unfinished state?

### Error log update
| Pattern | Cause | Count | Next review |
| :--- | :--- | :--- | :--- |
| Stative verb `know` in Continuous | L1 transfer | Fossilized (3x+) | Lesson 1 warm-up |
| Present Perfect with finished time (`last weekend`) | L1 transfer | Recurring (2x) | Lesson 1 warm-up |
| `good` instead of `well` after action verb | L1 transfer | New (1x) | Lesson 2 practice |
```

## Why these skills are short

`esl-error-feedback` is 72 lines and `esl-english-grammar` is 127 lines. Keeping both prompts compact leaves room in the context window for the student's actual writing, prior error log, and textbook unit.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
