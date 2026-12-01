# auto-research-starter

Design scaffold for a reusable auto-research template extracted from NVIDIA's Kernel Design Agents (KDA).

The core boundary is the separation between a writable research workspace and a read-only acceptance pipeline:

- `core`: task contract, candidate ledger, evaluation call, promotion gate
- `domain`: workload, baseline, evaluator, domain metrics
- `skill`: agent steps, stop conditions, read/write boundaries

## Status

Design scaffold. The invariant/domain boundary and planned layout are fixed; the task contract and runtime commands (`init`, `run`, `grade`, `promote`) are the next implementation step.

## Planned layout

```text
auto-research-starter/
  README.md
  docs/
    methodology.md
    task-contract.md
    domain-guide.md
  src/auto_research/
    cli.py
    contract.py
    ledger.py
    evaluate.py
    gate.py
  templates/task/
    TASK.md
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
