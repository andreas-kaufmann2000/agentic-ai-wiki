# Agent benchmarks

Agent benchmarks evaluate task completion in specified environments. Results are not directly interchangeable across different benchmark splits, scaffolds, tool permissions or budgets.

| Benchmark | Task | Primary source |
| --- | --- | --- |
| SWE-bench | Repair real repository issues | [Paper (2023)](https://arxiv.org/abs/2310.06770) |
| WebArena | Complete tasks on interactive websites | [Paper (2023)](https://arxiv.org/abs/2307.13854) |

The original SWE-bench dataset described 2,294 software issues from 12 Python projects; later variants use different subsets. WebArena assesses functional completion in controlled web environments. Neither is a universal measure of agent intelligence.

For every reported score, record model snapshot, benchmark version, agent harness, tool access, budget, date and source. Avoid treating vendor-reported results as independently reproduced.

[Regression failure analysis](../coding/regression-analysis.md) compares exact fault localization with test-based repair on historical software and hardware defects.

See [Evaluation methods](methods.md).

## Coding benchmarks

- [CursorBench](../coding/cursorbench.md) — repository-level coding-agent evaluation, cost comparisons and Python/C++ model selection.
- [SystemVerilog](../coding/systemverilog.md) — hardware-specific benchmark results and RTL verification.
- [HWE-Bench](../coding/hwe-bench.md) — historical hardware repairs, simulation tests and failure analysis.

## References and further reading

- [SWE-bench project](https://github.com/SWE-bench/SWE-bench)
- [WebArena paper](https://arxiv.org/abs/2307.13854)

*Initial editorial date: 2026-12-13.*
