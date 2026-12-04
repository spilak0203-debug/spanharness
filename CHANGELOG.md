# Changelog

## 0.1.3 - 2026-12-04

- Project documents hold the current state: roles update a topic's section in place and replace or delete what a new decision supersedes, instead of appending dated entries; the history stays in git. `research.md` keeps one checked date per topic. Changelogs and `docs/experiments.md` stay append-only logs.
- Working files made for one decision (per-direction designer drafts, long architect plans, split-work pieces) are deleted once the decision is recorded.
- A project's folder layout is decided at the start (`new-project`), following the stack's convention, and written in `README.md`, with separate folders for source data, generated results and logs. `coder` puts new files where it says and proposes a new top-level folder instead of making it.
- Generated results and logs stay out of git, and only the latest and the baseline are kept. `experimenter` lists superseded ones as deletion candidates; the orchestrator deletes them only after the user's OK.
- Test fix: the `now-offsets` case expects the read positions it writes to be kept; it had relied on the real clock being before 2026-12-01.

## 0.1.2 - 2026-11-28

- The orchestrator answers in the language the user's instructions name (else the one they write in): replies, progress notes, final reports and text inside visuals. Files and commits follow the project's convention.
- `coder` writes tests that fail when the behaviour they cover breaks: expected values come from the task, the spec or a hand calculation (not from the code under test), the task's real inputs are included, and fixtures, tolerances and thresholds are never loosened to make a test pass.
- `coder` comments only the why the code cannot show, in one line, and writes no comments that restate what the code does (was: follow the file's comment density).
- The Python implementation writes stdout and stderr as UTF-8 instead of the console's default encoding, as the PowerShell one does; on a Korean Windows a `report` error line came out in cp949.

## 0.1.1 - 2026-11-13

- New role `circuit` (fable · high) for circuit board (PCB) design in KiCad through `kicad-cli` and scripts, up to Gerber, BOM and placement files ready to order, plus wiring between modules; verified by calculation, and every design to be built and powered goes to `deep-reviewer` first.
- `coder` checks other holders of the same state, edge and hostile input, failure midway and repeats, and boundary tests before it returns, and does not return while a background command is still running.
- `architect`, `designer` and `modeler` report which of the requirement numbers they were handed their result does not meet.
- The orchestrator keeps the user's requirements and rejections as a numbered list in `docs/plan.md`, hands the list with every design or implementation hand-off, and checks the result against it before reporting.
- `designer` and `modeler` run on `fable` instead of `opus`.
- `architect` runs on `fable` at effort `high` instead of `opus` at `xhigh`.
- `scripts/prices.json` has Claude Fable 5.2 ($8 / $40 per million tokens, cache write $10, cache read $0.20).

## 0.1.0 - 2026-10-23

Initial release.

- 11 specialist subagents: architect, coder, reviewer, deep-reviewer, tester, experimenter, researcher, doc-writer, designer, modeler and harness-advisor.
- Orchestrator output style, opt-in: `/output-style spanharness:orchestrator`.
- `new-project` skill.
- Lessons recorder and `report` command, in Python (macOS, Linux) and PowerShell (Windows), both written to the specification in `docs/lessons-format.md`. Data goes to `~/.claude/lessons/`; `SPANHARNESS_RECORD=0` turns recording off.
- `lint` command that checks the repository against `tests/harness-rules.json`.
- Conformance tests that run the same cases through both implementations and compare the files byte for byte.
- CI on Windows (PowerShell 5.1), macOS and Linux, and on Python 3.8.
