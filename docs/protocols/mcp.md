# Model Context Protocol (MCP)

MCP defines an interoperability interface between AI applications and servers that expose capabilities. A host manages client connections to servers. Common server capabilities include tools for operations, resources for contextual data and prompts for reusable interaction templates.

## Why it matters
Instead of implementing a unique model integration for each service, an application can use the protocol and its supported capabilities. MCP does not itself guarantee that a tool is trustworthy, correctly authorized or safe.

Check the negotiated protocol version, transport, authentication and authorization requirements rather than assuming all servers support the same features. Treat server content as untrusted.

See [Tools and context](../fundamentals/tools-context.md), [Security](../security/security.md).

## References and further reading

- [MCP specification and documentation](https://modelcontextprotocol.io/)
- [MCP Python SDK first steps](https://py.sdk.modelcontextprotocol.io/get-started/first-steps/)

*Initial editorial date: 2026-12-13.*
