# Storage

A single SQLite file in WAL mode:

| table | holds |
|---|---|
| `memories` | the rows: type, domain, session, tags, content, status, confidence, timestamps, recheck date and source reference |
| `memory_domains` | the extra domains a memory belongs to, one row per path — every domain filter reads it |
| `memories_fts` | FTS5 (BM25, `porter unicode61`) over content + tags + domain + cross-listed domains, synced by triggers |
| `memories_vec` | [sqlite-vec](https://github.com/asg017/sqlite-vec) `vec0`, one cosine embedding per memory over that same text |
| `memory_usage` | how often each memory was read back, and when — fed by the MCP tools only |
| `edits` | full history; correcting a memory keeps the previous version |
| `relations` | typed edges between memories (`supersedes`, `relates_to`, `contradicts`, ...) |
| `diagrams`, `diagram_nodes`, `diagram_edges`, `diagram_node_links`, `diagram_jumps` | documented flows and what they point at |
| `optimization_runs`, `optimization_suggestions` | curation staged for human review |
| `meta` | store settings, plus the embedding model and dimension behind the vectors |

sqlite-vec hooks SQLite's transaction lifecycle, so a vector commits or rolls
back with the row it belongs to.
## Embeddings

A [model2vec](https://github.com/MinishLab/model2vec) static model
(`minishlab/potion-base-8M`) ships bundled in the package; `MEMAI_EMBED_MODEL`
selects another one by Hugging Face repo id or local path.

`meta` records the model name and dimension; if either changes, all vectors are
dropped and re-embedded in one transaction on the next connect, since vectors
from one model are meaningless in another's space. If the model cannot load,
writes proceed without vectors, retrieval degrades to keyword-only, and the
gaps are backfilled on a later connect.
