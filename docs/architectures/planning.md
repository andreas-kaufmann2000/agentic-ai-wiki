# Planning and execution

A plan-and-execute system separates proposing a sequence of tasks from executing them. Execution can be deterministic or model-directed. Plans are hypotheses, not guarantees: new observations may require replanning.

## Design choices
| Pattern | Advantage | Risk |
| --- | --- | --- |
| Fixed workflow | Predictable and testable | Limited adaptation |
| Online action selection | Responds to observations | Repeated actions |
| Explicit planning | Supports dependencies and checkpoints | Stale or overcomplicated plans |

Represent steps with prerequisites, expected outputs and stop conditions. Use deterministic validation and replan only when needed. Compare [ReAct](react.md) and [Multi-agent systems](multi-agent.md).

## References and further reading

- [ReAct paper (2022)](https://arxiv.org/abs/2210.03629)

*Initial editorial date: 2026-12-13.*
