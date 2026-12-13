# CursorBench

## CursorBench 4.1 (2026-12-13 snapshot)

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

## Lower-cost alternatives for Python development

The cost window above excludes several cheaper configurations. For Python projects where the reference is Claude Opus 5.5 High, a broader selection is useful. The following table uses the same CursorBench 4.1 snapshot and reports changes relative to the reference (percentage points for score and relative percentage for cost).

| Model and reasoning effort | Score | USD/task | Score change (pp) | Cost change |
| --- | ---: | ---: | ---: | ---: |
| GPT-6.3 Astra High | 62.1% | 4.27 | +7.6 | +10% |
| GPT-6.2 Astra Medium | 58.8% | 3.17 | +4.3 | -18% |
| Gemini 4 Neon Medium | 57.7% | 3.07 | +3.2 | -21% |
| GPT-6.2 Sol Max | 57.3% | 1.67 | +2.8 | -57% |
| GPT-6.3 Astra Medium | 56.5% | 1.86 | +2.0 | -52% |
| GPT-6.1 Terra Max | 54.6% | 1.56 | +0.1 | -60% |
| Claude Opus 5.5 High (reference) | 54.5% | 3.87 | 0.0 | 0% |
| GPT-6.2 Sol Extra High | 53.8% | 1.23 | -0.7 | -68% |
| GPT-6.2 Sol High | 53.0% | 1.06 | -1.5 | -73% |

GPT-6.2 Astra Medium has the highest observed score among configurations costing no more than the reference. GPT-6.2 Sol Max is a promising everyday alternative with a higher observed score and less than half the mean cost. GPT-6.1 Terra Max and GPT-6.2 Sol Extra High offer near-reference scores with substantial savings, but near-equality of point estimates does not establish statistical equivalence.

**Suggested model routing (engineering recommendation):**

| Task | Candidate |
| --- | --- |
| Everyday Python implementation | GPT-6.2 Sol Max |
| Complex implementation and debugging | GPT-6.2 Astra Medium |
| Particularly difficult engineering tasks | GPT-6.3 Astra High |
| Routine changes and unit tests | GPT-6.2 Sol High or Extra High |
| Independent second-model code review | Claude Opus 5.5 High |

A workload of 100 tasks at these benchmark mean costs would cost $387 with Opus 5.5 High, $317 with Astra 6.2 Medium, $167 with Sol 6.2 Max, or $123 with Sol 6.2 Extra High. Actual spending depends on task complexity, retry rates, caching and subscription pricing.

CursorBench does not provide a separate Python score in this leaderboard. Validate the recommendations on 10–20 representative Python tasks using the same repository state, prompts, tool access, test suite and budget. Track functional correctness, review effort, retries, latency and total cost per accepted change. Use repeated trials when practical; small benchmark differences may be noise.

## Python and C++ model selection

GPT-6.3 Astra High is the strongest candidate in the chosen price range on CursorBench. GPT-6.2 Astra Medium and Gemini 4 Neon Medium are alternatives when cost matters. These are engineering recommendations based on aggregate results, not proof of language-specific superiority. SWE-bench Multilingual provides complementary repository-level evidence for languages including C++, but provider-reported numbers and different harnesses should not be equated with CursorBench.

Evaluate models on representative local tasks under identical tool and budget constraints; compile or run tests and check regressions. For hardware design, see [SystemVerilog](systemverilog.md). For general evaluation principles, see [Agent benchmarks](../evaluation/benchmarks.md) and [Evaluation methods](../evaluation/methods.md).

## References and further reading

- [CursorBench official leaderboard](https://cursor.com/evals) — 4.1, checked 2026-12-13.
- [SWE-bench project](https://github.com/SWE-bench/SWE-bench)

*Initial editorial date: 2026-12-13.*
