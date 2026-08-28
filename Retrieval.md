# Retrieval

`search` is hybrid: FTS5 BM25 over content, tags and domains, plus cosine KNN
over the vectors (brute force, no ANN index), merged by reciprocal rank fusion.
Each result says which side matched (`match_source`: `fts` | `vec` | `both`) and
carries the raw `fts_rank` / `vec_distance`. Multi-term queries are OR'd on the
keyword side, so several paraphrases in one call all help.

Three values shape the fusion: the vector arm carries less than a full vote,
each arm fetches exactly `limit` rows before the merge, and a neighbour past the
distance cut is dropped rather than returned as the nearest of a bad lot. All
three are calibrated against the bundled model and one corpus —
`tools/bench-retrieval.py` re-measures them, and a change to `MEMAI_EMBED_MODEL`
needs it. BM25 is weighted per column: `domain` and `also_domains` are indexed
so a scope name is findable, not so that every row filed under `acme/cache`
outranks the one memory that discusses the cache.

Three annotations ride along. `succeeded_by` names a memory that supersedes this
one, read from the relations graph. `collapsed` names near-identical results
folded into this one — on for the MCP tools, off for the dashboard, which has to
*see* the copies. `confidence: contradicted` sorts behind everything that still
holds, without disappearing.

Every list-style read is snippet-truncated at 400 characters and carries
`est_tokens`, the estimated cost of the record's *full* content — a fixed ratio
over the character length, not a tokenizer — so a `get_memory(uid)` has a price
before it is called. `pulse` prices every record it hands over; `get_memory`
does not, having already returned the whole thing.

Both retrievers only *widen the candidate set*; whether a candidate answers the
query is the calling agent's judgement. `list_by_domain` / `list_recent` are the
fallback for a search that comes back thin, and they — with `pulse` — sort by
`created_at DESC`, never by similarity. `pulse` returns the state of a scope
rather than its contents: each list stops at a handful, and its `scope` block
reports the rest (`paths`, `total`, `by_type`, `not_shown`, `subdomains`).
## Measuring retrieval

`tools/bench-retrieval.py` scores a store against ground truth the store
already holds: a diagram step's label and the memory linked to explain it, and
`relates_to` edges. Both are pairs a *person* asserted were related, so no
labelling session is needed.

```sh
python tools/bench-retrieval.py --home /path/to/a-copy-of-a-store
```

It reports recall@k per arm and fused, the ceiling any fusion of those two arms
could reach, and how far off the misses were. Point `MEMAI_EMBED_MODEL` at
another model and run it again to compare. Run it against a *copy*: opening a
store applies any pending migration.
