# Admin dashboard

`memai-admin` (or `python -m memai.admin`) serves a local web dashboard over
the same store at `http://127.0.0.1:8888` (loopback only;
`--host`/`--port`/`MEMAI_ADMIN_PORT` to change):

- **Overview** — counts, confidence meter, per-type distribution, 30-day
  activity, vector coverage, recent memories, active domains.
- **Memories** — hybrid search + filters (type/domain/status/confidence/
  session), bulk actions, and a record drawer: edit content with history and
  line-level diffs, edit metadata with re-embedding (cross-listings included),
  confidence triage, archive/restore, relations, guarded purge. A row that
  matches a domain filter only by cross-listing says so.
- **Graph** — force layout of the relations graph; drag, zoom, click to
  inspect, link mode to create relations.
- **Diagrams** — the documented flows, and a canvas editor for one: add and
  patch steps and edges, drag the arrangement, attach memories to a step, jump
  to another flow, relayout, export mermaid.
- **Domains** — the tree, one expandable row per level with filed, subtree and
  cross-listed counts. Move/rename/merge (re-homes the subdomains too; every
  affected row is re-embedded and audited), archive/delete, casing policy and
  normalization, spelling-drift detection between siblings (`acme/Cache` vs
  `acme/cache`).
- **Optimization** — the staged runs: each suggestion as the set before and
  after, applied or rejected one at a time or in a batch behind a safety
  backup, and undone individually.
- **Maintenance** — integrity/FTS/vector health checks, FTS rebuild, vector
  backfill/re-embed, orphan cleanup, VACUUM, timestamped backups
  (`VACUUM INTO`), render retention, a dedup review queue, the audit trail.

Destructive-action parity with the MCP tools is kept: archiving is the default
"delete", purging demands the literal `DELETE <uid>` typed into the UI.

It is meant to run on the machine that holds the store, so it has no login: it
binds to loopback and refuses cross-origin requests — any `Sec-Fetch-Site` or
`Origin` that is not this server, and any write that is not
`application/json`, so another page you have open cannot POST to your port.
`--host` on something other than loopback serves the whole store to anyone who
can reach it, and prints a warning saying so.

It runs on Starlette + uvicorn, which the `mcp` SDK pulls in anyway (declared
here too, since this package imports them and the SDK does not bound them). The
front end is plain ES modules, no build step: `webui/core/` for the router and
shared machinery, `webui/views/` one module per section,
`webui/diagram-engine.js` for the canvas. UI text lives in
`webui/i18n/<code>.json`, one file per language — English and pt-BR ship, and
only the fallback and the active locale are fetched. Roboto is bundled in
`webui/fonts/`, under the SIL Open Font License 1.1 (`webui/fonts/OFL.txt`,
separate from MemAI's MIT licence).
## Export and import

`VACUUM INTO` makes a byte-perfect copy of the store, which restores a machine
and answers nothing else: you cannot diff two of them, grep one, put one in a
review, or carry a domain to another store. `memai-store` writes the same
content as text.

```sh
memai-store export --out memories.jsonl              # round-trippable
memai-store export --format md --domain acme/x100    # to read and grep
memai-store import memories.jsonl --dry-run
```

`jsonl` is one record per line — every column, cross-listings, relations, and
whole diagram graphs including the positions somebody arranged by hand — so a
diff is per memory. `md` is one document grouped by domain, export only.

An import writes what is not already there and skips what is, so running it
twice changes nothing, and the local row always wins. uids and timestamps come
across unchanged, so every relation, node link and jump keeps pointing at the
record it named. The FTS index and the vectors are rebuilt from the content,
and the edit history is not carried: that is what the binary backup is for.
