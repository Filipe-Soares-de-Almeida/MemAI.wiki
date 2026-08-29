# MemAI

Long-term memory for agentic coding, built for Claude Code. This wiki covers how
the parts work; the [README](https://github.com/Filipe-Soares-de-Almeida/MemAI#readme)
covers what it is, how to install it and how to run the dashboard.

## Pages

| page | what it covers |
|---|---|
| [Storage and embeddings](Storage-and-embeddings) | the tables, and the bundled model behind the vectors |
| [Retrieval](Retrieval) | hybrid BM25 + vector search, what a result carries, how to re-measure it |
| [Domains](Domains) | paths, subtree reads, and belonging to more than one |
| [Diagrams](Diagrams) | documenting a routine as a graph, and reading it back |
| [Curation](Curation) | confidence, decay, staged suggestions, dedup |
| [Tools](Tools) | every MCP tool, and the sets that trim the schema cost |
| [Hooks and the warden](Hooks-and-the-warden) | the four hook events, the skills, and the subagent that consults the store on a session's behalf |
| [Dashboard](Dashboard) | every view, and export/import |
