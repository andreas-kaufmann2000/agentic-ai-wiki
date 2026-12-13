# Memory and retrieval

Working memory is the state needed for the current task; persistent memory preserves selected information across sessions. Retrieval-augmented generation (RAG) retrieves external evidence for inclusion in model context. It can support memory but is not synonymous with memory.

## Design recommendations
Store durable facts with source and timestamp. Use retrieval metadata and permissions to avoid surfacing irrelevant or unauthorized records. Provide deletion and correction mechanisms. Evaluate retrieval recall as well as end-to-end groundedness.

A wiki is a useful external knowledge store: search for relevant articles, retrieve the current content, then revise through version control rather than trusting an agent's conversational recollection.

See [Context engineering](../fundamentals/tools-context.md) and [Reflection](../architectures/reflection.md).

## References and further reading

- [Reflexion (2023)](https://arxiv.org/abs/2303.11366)
- [Lewis et al., Retrieval-Augmented Generation (2020)](https://arxiv.org/abs/2005.11401)

*Initial editorial date: 2026-12-13.*
