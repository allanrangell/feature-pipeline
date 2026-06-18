# feature-pipeline

A five-stage feature pipeline for Claude Code. Turns a single feature request into reviewed, tested code by chaining specialized agents, each doing only its own job.

## Stages

| Stage | Agent | Model | Output |
|---|---|---|---|
| 1 | Planner | Opus | `.pipeline/spec.md` |
| 2 | Designer | Opus | `.pipeline/ui-spec.md` |
| 3 | Coder | Sonnet | implementation + `.pipeline/changes.md` |
| 4 | Tester | Sonnet | tests + `.pipeline/test-results.md` |
| 5 | Reviewer | Opus | `.pipeline/review.md` (SHIP / NEEDS WORK / BLOCK) |

## Usage

```
/ship <feature request>
```

The command runs all five stages in order, confirming each handoff file exists before continuing. On a `NEEDS WORK` verdict it runs one automatic fix cycle (Coder → Tester → Reviewer); if it still isn't `SHIP`, it stops and asks you. `BLOCK` halts immediately.

Each run archives the previous run's artifacts to `.pipeline/archive/<slug>-<timestamp>/` so nothing is overwritten.

## Design principles

- **Separation of duties** — each agent does one job. The Tester does not fix code; the Reviewer is read-only.
- **Spec is the source of truth** — the Tester derives test cases from the spec, not from what the Coder claims it built.
- **Hard stops on ambiguity** — every stage halts if its inputs are missing or contain open questions.
