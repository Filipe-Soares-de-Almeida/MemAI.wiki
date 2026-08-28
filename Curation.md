# Curation

A memory about code is true until the code changes, and nothing in a store
notices that. The durable writers (`note`, `anti_pattern`, `reasoning`,
`diagram`) take `review_after` — a date, or a span from today like `90d` — which
is the writer's own estimate of when its claim stops being safe to trust
unchecked, and `source_ref`, which says what to check it against. Both are
optional and most memories should leave them empty; a date nobody meant is
worse than none.

What they buy is that the store can flag its own decay: `pulse` reports
`scope.stale` when a scope holds memories whose date has passed, `optimize_scan`
marks each one `due` and lists its `source_ref`, and a curation pass pushes a
date out with a `review` suggestion after actually rechecking. Verifying a
`source_ref` against a live tree is not something the store does — it has no way
to know where that tree is.

Curation starts at the write. A writer probes the store for what it just wrote
and returns `similar` when something crosses the threshold, plus one line on
what to do about it, while the agent still has the context that produced the
text. It never blocks the write. Diagrams are out on both sides, archived rows
are out, and consecutive checkpoints of one effort are out — they share a
skeleton by design.

`dedup_scan` surfaces likely-duplicate pairs by lexical overlap. The full pass
is two tools: `optimize_scan` dumps the corpus compactly — each memory's
curation fields, the relation edges, dedup hints, domain-variant clusters, flat
domains that already spell a hierarchy, and per-memory `anchors` (URLs, paths,
identifiers) to check against live facts — with paging and `since` for
incremental passes. It also carries `recalls`/`last_recall` per memory and
`never_recalled` over the whole corpus: without those a pass judges text, and
cannot tell the note answered three times a week from the one nobody has needed
since it was written. `optimize_stage` writes a batch of suggestions to a run:
`compact`, `reword`, `retag`, `redomain`, `crosslist`, `set_confidence`,
`review`, `archive`, `link`, `merge`, `distill`.

Nothing is applied there: the human reviews each one in the dashboard, which
backs up before the first apply and can undo any of them. Destructive kinds
require a non-empty `verified` describing the live-facts check behind them.

`forget` is a soft delete — content kept, row out of default search/list output
(`status: archived`). `purge_memory` permanently deletes the row plus its edit
history and relations, gated on a `confirm_phrase` equal to `"DELETE <uid>"`.
