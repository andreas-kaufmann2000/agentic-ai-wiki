# SystemVerilog

Coding agents for hardware description and verification require evaluation beyond general software engineering benchmarks.

## Hardware-specific benchmarks

Hardware-specific simulation-based evaluation is more relevant. On Mercor's 517-task public CVDP evaluation, Claude Opus 5.5 Max scored 64.1% pass@1, Claude Fable 5.1 Max scored 62.6%, and Fable 5.1 High scored 61.2%. No comparable results for Opus 5.5 High, GPT-6.3 Astra, GPT-6.2 Astra or Gemini 4 Neon were verified in the retrieved leaderboard. Opus 5.5 High is therefore a candidate for routine RTL work, not an established winner at the selected budget.

### CVDP results (2026-12-13 snapshot)

| Model and reasoning effort | Pass@1 |
| --- | ---: |
| Claude Opus 5.5 Max | 64.1% |
| Claude Fable 5.1 Max | 62.6% |
| Claude Fable 5.1 High | 61.2% |

### HWE-Bench v1.1 and specialized agents

[OriGent](origent.md) demonstrates post-training for repository-level hardware repair, improving Qwen3.6-35B-A3B from 40.8% to 74.2% on 417 tasks through supervised tool-use trajectories and online reinforcement learning. [HWE-Bench](hwe-bench.md) spans several hardware projects and languages; its results are not directly comparable with CVDP or SystemVerilog-only evaluations. The article documents the results, harness and training methodology (December 2026).

## Validation and model selection

Evaluate models on representative local tasks under identical tool and budget constraints. For RTL, use lint, simulation, assertions and synthesis as appropriate. SystemVerilog verification tasks (UVM and SVA) warrant separate evaluation.

For simulation failures and assertion counterexamples, see [Regression failure analysis](regression-analysis.md#hardware-verification).

See [CursorBench](cursorbench.md) for general coding-agent cost comparisons and [Evaluation methods](../evaluation/methods.md) for evaluation methodology.

## References and further reading

- [Mercor CVDP leaderboard](https://www.mercor.com/apex/oss-benchmarks/oss-cvdp-leaderboard/) — checked 2026-12-13.
- [NVIDIA CVDP benchmark](https://github.com/NVlabs/cvdp_benchmark) — hardware design and verification tasks.

*Initial editorial date: 2026-12-13.*
