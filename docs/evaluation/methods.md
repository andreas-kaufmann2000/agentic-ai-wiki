# Agent evaluation methods

Measure the entire system, not just its underlying model. Define a representative task set, an observable success criterion, resource budgets and a fixed evaluation protocol.

| Metric | Interpretation |
| --- | --- |
| Task success | Completed tasks / attempted tasks |
| Precision | Correct positive predictions / predicted positives |
| Recall | Correct positive predictions / actual positives |
| Latency | End-to-end time, including tools |
| Cost | Tokens and tool charges per task or success |

For code agents, use executable tests plus review. For research agents, verify citations and factual support. For write-capable agents, track unauthorized and erroneous actions separately. Report uncertainty and repeated trials where feasible. Compare the same task set, tool access and budget.

See [Benchmarks](benchmarks.md).

## References and further reading

- [SWE-bench (2023 preprint)](https://arxiv.org/abs/2310.06770)
- [WebArena (2023 preprint)](https://arxiv.org/abs/2307.13854)

*Initial editorial date: 2026-12-13.*
