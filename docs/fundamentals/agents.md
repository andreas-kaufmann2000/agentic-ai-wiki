# LLM agents

An LLM agent is a software system that uses a language model to select actions toward an objective. The surrounding runtime supplies state, tools, execution controls and termination conditions. Unlike a single-turn chatbot, an agent can repeatedly observe outcomes and choose what to do next.

## Typical control loop
```mermaid
flowchart TD
    G[Goal and state] --> M[Model chooses action or answer]
    M --> D{Tool needed?}
    D -->|Yes| P[Validate permission and arguments]
    P --> T[Execute tool]
    T --> O[Record observation]
    O --> M
    D -->|No| F[Return result]
```
A deterministic workflow routes tasks using predefined logic; an agent allows the model to influence routing. Hybrid designs are common and often easier to test. Limit iterations, execution time, token budget and tool scope.

## Related topics
[Tools and context](tools-context.md), [ReAct](../architectures/react.md), [Evaluation](../evaluation/methods.md).

## References and further reading

- [ReAct, Yao et al. (2022 preprint)](https://arxiv.org/abs/2210.03629)
- [OpenAI Agents SDK documentation](https://openai.github.io/openai-agents-python/)

*Initial editorial date: 2026-12-13.*
