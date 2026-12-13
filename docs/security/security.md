# Agent security and safety

Agents can expose a larger attack surface than chatbots because they may read external content and perform actions. Prompt injection occurs when untrusted content attempts to influence agent behavior contrary to its intended instructions.

## Defense in depth
- Enforce authorization outside the model, with least-privilege tools and scoped credentials.
- Separate reading untrusted content from executing consequential actions.
- Require explicit approvals for sensitive writes, disclosures or irreversible changes.
- Isolate execution, limit network access and audit tool calls.
- Use bounded retries and resource limits.

No single prompt or guardrail provides a complete security boundary. Test adverse cases and verify that authorization holds even if the model emits incorrect tool arguments.

See [MCP](../protocols/mcp.md) and [Evaluation](../evaluation/methods.md).

## References and further reading

- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [OpenAI Agents SDK guardrails](https://openai.github.io/openai-agents-python/guardrails/)

*Initial editorial date: 2026-12-13.*
