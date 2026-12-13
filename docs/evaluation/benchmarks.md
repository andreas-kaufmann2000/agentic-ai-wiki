# Agent benchmarks

Agent benchmarks evaluate task completion in specified environments. Results are not directly interchangeable across different benchmark splits, scaffolds, tool permissions or budgets.

| Benchmark | Task | Primary source |
| --- | --- | --- |
| SWE-bench | Repair real repository issues | [Paper (2023)](https://arxiv.org/abs/2310.06770) |
| WebArena | Complete tasks on interactive websites | [Paper (2023)](https://arxiv.org/abs/2307.13854) |

The original SWE-bench dataset described 2,294 software issues from 12 Python projects; later variants use different subsets. WebArena assesses functional completion in controlled web environments. Neither is a universal measure of agent intelligence.

For every reported score, record model snapshot, benchmark version, agent harness, tool access, budget, date and source. Avoid treating vendor-reported results as independently reproduced.

See [Evaluation methods](methods.md).

## Coding-agent selection at a comparable task cost

### CursorBench 4.1 (2026-12-13 snapshot)

CursorBench 4.1, introduced on 2026-11-18, measures repository-level engineering tasks using Cursor's agent evaluation harness. The leaderboard reports the mean API cost, token usage and agent steps. The cost reflects published token tariffs, including cache operations, rather than a subscription charge or fixed task budget.

To compare models near Claude Opus 5.5 High ($3.87 per task), this snapshot defines a comparable cost as within 25% of that reference ($2.9025–$4.8375). The five highest-scoring distinct models in this range, including the reference, are:

| Model and reasoning effort | Score | USD/task | Tokens/task | Steps/task |
| --- | ---: | ---: | ---: | ---: |
| GPT-6.3 Astra High | 62.1% | 4.27 | 15,757 | 50 |
| GPT-6.2 Astra Medium | 58.8% | 3.17 | 13,362 | 47 |
| Gemini 4 Neon Medium | 57.7% | 3.07 | 47,059 | 41 |
| Gemini 4 Hydrogen High | 57.3% | 4.57 | 113,807 | 77 |
| Claude Opus 5.5 High | 54.5% | 3.87 | 56,162 | 64 |

A cheaper option outside this range is GPT-6.2 Sol Max (57.3%, $1.67/task). The overall leader, GPT-6.3 Astra Max (67.7%, $11.36/task), is substantially more expensive. These are aggregate scores on the 4.1 task set, not separate C++, Python or SystemVerilog scores. Exact model snapshot identifiers and per-task budgets are not specified in the retrieved leaderboard. Small differences may reflect evaluation variance.

### Language-specific selection

- **Python and C++:** GPT-6.3 Astra High is the strongest candidate in the chosen price range on CursorBench. GPT-6.2 Astra Medium and Gemini 4 Neon Medium are alternatives when cost matters. These are engineering recommendations based on aggregate results, not proof of language-specific superiority. SWE-bench Multilingual provides complementary repository-level evidence for languages including C++, but provider-reported numbers and different harnesses should not be equated with CursorBench.
- **SystemVerilog:** Hardware-specific simulation-based evaluation is more relevant. On Mercor's 517-task public CVDP evaluation, Claude Opus 5.5 Max scored 64.1% pass@1, Claude Fable 5.1 Max scored 62.6%, and Fable 5.1 High scored 61.2%. No comparable results for Opus 5.5 High, GPT-6.3 Astra, GPT-6.2 Astra or Gemini 4 Neon were verified in the retrieved leaderboard. Opus 5.5 High is therefore a candidate for routine RTL work, not an established winner at the selected budget.
- **Validation:** Evaluate models on representative local tasks under identical tool and budget constraints. For C++ and Python, compile or run tests and check regressions; for RTL, use lint, simulation, assertions and synthesis as appropriate. SystemVerilog verification tasks (UVM and SVA) warrant separate evaluation.

## References and further reading

- [CursorBench official leaderboard](https://cursor.com/evals) — 4.1, checked 2026-12-13.
- [Mercor CVDP leaderboard](https://www.mercor.com/apex/oss-benchmarks/oss-cvdp-leaderboard/) — checked 2026-12-13.
- [NVIDIA CVDP benchmark](https://github.com/NVlabs/cvdp_benchmark) — hardware design and verification tasks.
- [SWE-bench project](https://github.com/SWE-bench/SWE-bench)
- [WebArena paper](https://arxiv.org/abs/2307.13854)

*Initial editorial date: 2026-12-13.*
