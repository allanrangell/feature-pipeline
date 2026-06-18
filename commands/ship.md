Run the full feature pipeline for: $ARGUMENTS

Execute these stages in order. Do not skip ahead. After each stage, confirm the handoff file exists before starting the next.

---

**Stage 0 — Isolate the run**
Before anything else, preserve any prior run so it is not overwritten:
- If `.pipeline/` contains files from a previous run, move them to `.pipeline/archive/<slug>-<timestamp>/`, where `<slug>` is a short kebab-case version of the feature request and `<timestamp>` is `YYYYMMDD-HHMMSS`.
- Then ensure `.pipeline/` is empty (except for `archive/`) so this run starts clean.
- Do not archive or touch anything already inside `.pipeline/archive/`.

**Stage 1 — Planner**
Run the `planner` agent with the feature request.
Confirm `.pipeline/spec.md` exists before continuing.
If the spec contains OPEN QUESTIONS, stop and surface them to the user before proceeding.

**Stage 2 — Designer**
Run the `designer` agent.
Confirm `.pipeline/ui-spec.md` exists before continuing.
If the UI spec contains DESIGN QUESTIONS, stop and surface them to the user before proceeding.

**Stage 3 — Coder**
Run the `coder` agent.
Confirm `.pipeline/changes.md` exists before continuing.

**Stage 4 — Tester**
Run the `tester` agent.
Confirm `.pipeline/test-results.md` exists before continuing.
If test-results.md reports any failures, stop and report them to the user. Do not proceed to review until the failures are resolved.

**Stage 5 — Reviewer**
Run the `reviewer` agent.
Read `.pipeline/review.md` and act on the verdict:
- `SHIP` — pipeline complete; summarize what was built
- `BLOCK` — surface the blocking issues immediately and halt; do not attempt a fix cycle
- `NEEDS WORK` — run one fix cycle (see below)

**Fix cycle (NEEDS WORK only, maximum one)**
Run the `coder` agent again, passing it `.pipeline/review.md` so it fixes exactly what the Reviewer flagged and nothing else.
Re-run the `tester` agent.
Re-run the `reviewer` agent.
Then:
- If the new verdict is `SHIP` — pipeline complete; summarize what was built and note that a fix cycle was run
- If the verdict is still `NEEDS WORK` or `BLOCK` — stop. Report the remaining issues to the user and ask how to proceed. Do not run a second fix cycle.
