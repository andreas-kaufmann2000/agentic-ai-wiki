# ReAct

ReAct (Reasoning and Acting) is an approach in which a model interleaves task-directed reasoning with actions and observations. Its original research examined knowledge tasks and interactive environments. In modern implementations the runtime can represent actions using structured tool calls rather than parsing free-form text.

Example: a research agent searches for a paper, checks whether the result supports the question, retrieves additional evidence and produces a cited answer.

## Tradeoffs
Feedback can correct an initial assumption, but loops can repeat failed actions or consume excessive resources. Evaluate against a direct answer and a fixed workflow under comparable budgets. Do not depend on access to a model's private reasoning; observable actions and results are sufficient for runtime control.

See [LLM agents](../fundamentals/agents.md) and [Planning](planning.md).

## References and further reading

- [Yao et al., ReAct: Synergizing Reasoning and Acting in Language Models (2022 preprint)](https://arxiv.org/abs/2210.03629)

*Initial editorial date: 2026-12-13.*
