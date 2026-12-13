# OpenAI Agents SDK

The OpenAI Agents SDK provides a Python runtime for defining agent instructions and tools, coordinating model calls and delegating work. The documentation distinguishes agent tools, handoffs, guardrails and tracing.

## Minimal illustrative example
Install the openai-agents package in an isolated environment and configure credentials outside source control.
```python
from agents import Agent, Runner

agent = Agent(name="Researcher", instructions="Explain one concept concisely.")
result = Runner.run_sync(agent, "What is an agent loop?")
print(result.final_output)
```
This example is illustrative, not executed here. Consult the current SDK documentation for version-specific setup, async execution and configuration.

Tracing helps diagnose runs; review privacy implications before recording sensitive inputs. Guardrails complement rather than replace tool-level authorization.

See [Multi-agent systems](../architectures/multi-agent.md) and [Agent security](../security/security.md).

## References and further reading

- [Official SDK documentation](https://openai.github.io/openai-agents-python/)
- [Tracing](https://openai.github.io/openai-agents-python/tracing/)
- [Guardrails](https://openai.github.io/openai-agents-python/guardrails/)

*Initial editorial date: 2026-12-13.*
