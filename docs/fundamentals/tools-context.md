# Tools and context engineering

Tools connect a model to operations such as retrieval, calculation and external state changes. A tool interface generally specifies its name, purpose and argument schema; the runtime validates arguments and executes the operation.

Context engineering concerns which instructions, history, retrieved documents, tool results and state are presented to the model at each step. More context is not always better: irrelevant text increases cost and may distract the model.

## Engineering recommendations
- Separate trusted instructions from untrusted tool outputs.
- Prefer structured arguments and concise results.
- Make write operations explicit and idempotent where possible.
- Summarize history cautiously; maintain authoritative state outside the model.

See [MCP](../protocols/mcp.md), [Memory and RAG](../memory/memory-rag.md), and [Security](../security/security.md).

## References and further reading

- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
- [MCP Python SDK first steps](https://py.sdk.modelcontextprotocol.io/get-started/first-steps/)

*Initial editorial date: 2026-12-13.*
