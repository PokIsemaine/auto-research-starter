# auto-research-starter

Design scaffold for a reusable auto-research template extracted from NVIDIA's Kernel Design Agents (KDA).

The core boundary is the separation between a writable research workspace and a read-only acceptance pipeline:

- `core`: task contract, candidate ledger, evaluation call, promotion gate
- `domain`: workload, baseline, evaluator, domain metrics
- `skill`: agent steps, stop conditions, read/write boundaries

## Status

Design scaffold. The invariant/domain boundary and planned layout are fixed; the task contract and runtime commands (`init`, `run`, `grade`, `promote`) are the next implementation step.

## Planning with Humanize

The template uses [Humanize](https://github.com/PolyArch/humanize) as an optional planning and review loop, not as the evaluator.

```text
agent draft -> docs/draft.md
Humanize gen-plan -> docs/plan.md
Humanize start-rlcr-loop -> candidates + code review
grade / promote -> authoritative acceptance
```

Install the Claude Code plugin:

```text
/plugin marketplace add PolyArch/humanize
/plugin install humanize@PolyArch
```

Then run:

```text
/humanize:gen-plan --input docs/draft.md --output docs/plan.md
/humanize:start-rlcr-loop docs/plan.md
```

Humanize's Codex review is advisory. `eval/` and `promote` still decide whether a candidate is correct and promotable. The loop must not edit `baseline/`, `eval/`, or `promote/`.

## Planned layout

```text
auto-research-starter/
  README.md
  docs/
    methodology.md
    task-contract.md
    domain-guide.md
    humanize.md
  src/auto_research/
    cli.py
    contract.py
    ledger.py
    evaluate.py
    gate.py
  templates/task/
    TASK.md
    docs/
      draft.md
      README.md
    baseline/
    candidates/
    eval/
    knowledge/
    ledger/
    promote/
  domains/
    kda/
    python-opt/
  skills/
    auto-research/
      SKILL.md
      references/
  tests/
```

## References

- [KDA](https://github.com/NVlabs/kda)
- [KernelWiki](https://github.com/mit-han-lab/KernelWiki)
- [KDA-Pilot](https://github.com/BBuf/KDA-Pilot)
