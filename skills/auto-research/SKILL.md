---
name: auto-research
description: Run an auto-research task inside the writable research workspace, using Humanize for planning and review while leaving evaluation and promotion to the fixed gate.
---

# Auto Research

Use this skill when working inside a task created from `templates/task/`.

## Read first

1. `TASK.md`
2. `docs/draft.md`
3. `eval/README.md` or the task's evaluator interface

## Plan

If Humanize is available:

```text
/humanize:gen-plan --input docs/draft.md --output docs/plan.md
```

Then run:

```text
/humanize:start-rlcr-loop docs/plan.md
```

If Humanize is unavailable, write `docs/plan.md` manually.

## Write boundary

You may write:

- `candidates/`
- `docs/draft.md`
- `docs/plan.md`
- run logs and profile evidence under `docs/`

Do not write:

- `baseline/`
- `eval/`
- `promote/`
- `ledger/candidates.jsonl`

## Loop

1. Pick one hypothesis from the plan.
2. Implement one candidate under `candidates/`.
3. Run `grade`.
4. Append the result through the task runner, not by editing the ledger directly.
5. If the candidate fails, record it and revise the hypothesis.

## Stop conditions

Stop when `promote` accepts a candidate, the budget is exhausted, or the next step would require editing a read-only path.

Humanize review is advisory. `grade` and `promote` are authoritative.
