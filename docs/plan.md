# Requirements

## Circuit wiring role

1. Circuit wiring work goes to an agent that runs on `fable`.
2. It is a new role, not an extension of `modeler` or `designer`.
3. Every circuit design that will be wired and powered goes to `deep-reviewer` before it is wired, not only designs that affect purchases.
4. user: the role is for circuit board (PCB) design, not only wiring between modules.
5. user: it goes all the way to files ready to order: schematic → footprints → board layout (placement · routing) → DRC → Gerber · BOM · placement (CPL) files.
6. user: the tool is KiCad (the agent works through its text files and `kicad-cli` / scripts, not the GUI).

## Comments and review

1. user: coder comments must not steer the reviewer; review should rest on the code.
2. Comments are not banned: coder writes only the why the code cannot show, in one line, and no comments that restate what the code does.
3. user: compare the change against the current roles with an A/B run before trusting it.
4. A/B 2026-11-13 (reviewer, 5 tasks × 3 runs): adding "treat comments and the author's report as claims to check" to reviewer was inconclusive (B won 2 of 5 tasks, A won none; both arms caught every planted misleading-comment defect). The sentence was reverted; reviewer's checklist already flags a comment that differs from the code.
5. user: reviewer does not write comments; it stays read-only. Wrong or missing comments are reported as findings and coder fixes them.

## Docs and folder layout

1. user: documents hold the current state. They are updated in place, not appended to.
2. A decision that replaces an earlier one rewrites or deletes the old text; the history stays in git.
3. Sections are by topic or component, not by date. `research.md` keeps one "checked" date per topic.
4. Working files made for one decision (per-direction drafts, long plans) are deleted once the decision is in `design.md`.
5. `experiments.md` stays an append-only log; it is a record of attempts by nature.
6. user: a project's folder layout is decided at the start, following the stack's convention, and written in `README.md`. Files go where it says; a new top-level folder is proposed before it is made.
7. Existing projects are not migrated by this change.
8. user: a project's data and logs are managed too, not only its documents. The harness's own lessons records are out of scope here.
9. Data, generated results and logs each have their own folder in the `README.md` layout. Source data is input and is not edited; its origin and how to fetch it are written down. Generated results and logs are reproducible and stay out of git.
10. user: of generated results and logs, only the latest and the baseline are kept. A superseded one has its numbers recorded in `experiments.md` first, then is deleted after the list is shown and the user OKs it.
