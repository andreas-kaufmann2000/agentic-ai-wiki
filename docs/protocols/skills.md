# Agent Skills

An agent skill packages reusable task guidance and optional supporting materials so an agent can discover and load specialized procedures. A common convention uses a directory containing a SKILL.md instruction document.

Skills differ from tools: a skill describes how to undertake a task, while a tool performs a callable operation. A skill may instruct an agent to use several tools or scripts.

Assess the trustworthiness of a skill before loading it. Treat executable scripts as code requiring review and constrained permissions. Consult the adopting platform's implementation for discovery and loading behavior.

See [Tools and context](../fundamentals/tools-context.md).

## References and further reading

- [Agent Skills specification](https://agentskills.io/specification)

*Initial editorial date: 2026-12-13.*
