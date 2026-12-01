# Humanize integration

Humanize is the template's optional planning and review loop. It sits inside the research workspace; it does not own acceptance.

## Why it fits

KDA's minimal flow writes a short plan draft and then turns it into an executable plan, either manually or with a planning tool. Humanize automates that step and adds a Codex review loop:

```text
docs/draft.md
  -> Humanize gen-plan
  -> docs/plan.md
  -> Humanize RLCR loop
  -> candidates + review feedback
  -> grade / promote
```

## Install

Humanize is a Claude Code plugin. In the agent session:

```text
/plugin marketplace add PolyArch/humanize
/plugin install humanize@PolyArch
```

The review loop requires the Codex CLI.

## Use

Write the task-specific draft first:

```text
docs/draft.md
```

Generate the executable plan:

```text
/humanize:gen-plan --input docs/draft.md --output docs/plan.md
```

Run the implementation/review loop:

```text
/humanize:start-rlcr-loop docs/plan.md
```

If Humanize is unavailable, write `docs/plan.md` manually and keep the same boundary.

## Authority

Humanize's Codex review is a code-review loop. It is not the evaluator and cannot promote a candidate.

- `eval/` defines correctness and performance.
- `grade` runs the fixed evaluator.
- `promote` checks correctness, end-to-end behavior, fallback, and evidence.
- Humanize review feedback can ask for another iteration, but a passing review does not override a failed `grade`.

## Write boundary

The loop may write:

- `candidates/`
- `docs/draft.md`
- `docs/plan.md`
- run logs and profile evidence under `docs/`

The loop must not write:

- `baseline/`
- `eval/`
- `promote/`
- `ledger/candidates.jsonl` (only `run`/`grade` append records)

If the loop needs a change to `eval/`, stop and revise the task contract instead.
