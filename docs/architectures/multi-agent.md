# Multi-agent systems

Multi-agent architectures use multiple model-driven roles or independently running agent instances. Common arrangements include sequential pipelines, concurrent workers, a supervisor routing tasks, and a generator–critic loop.

## Delegation choices
An agent-as-tool returns a result to its caller, while a handoff transfers responsibility within the workflow. A supervisor can aggregate worker results, but shared state, duplicated effort and contradictory decisions require explicit handling.

Prefer a single agent or deterministic pipeline until an experiment demonstrates that delegation adds value. Track coordination overhead, cost and end-to-end task success. Give workers narrowly scoped tools and clear output contracts.

See [Reflection](reflection.md), [OpenAI Agents SDK](../frameworks/openai-agents.md).

## References and further reading

- [OpenAI Agents SDK: Handoffs](https://openai.github.io/openai-agents-python/handoffs/)
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)

*Initial editorial date: 2026-12-13.*
