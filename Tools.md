# Tools

Every MCP tool the server offers — 42 in all, in three groups. `help()` lists
them with a one-line summary, and `help(command="<name>")` returns a tool's
signature and full documentation, read live from the code.

## Tool groups

Every tool's schema is sent with every request, whether the session uses it or
not. `MEMAI_TOOLS` picks the groups to publish; `core` is always on.

| `MEMAI_TOOLS` | tools | schema cost per request (approx.) |
|---|---|---|
| `full` *(default)* | 42 | ~14k tokens |
| `core,curation` | 36 | ~12k tokens |
| `core,diagrams` | 33 | ~11k tokens |
| `core` | 27 | ~9k tokens |

`help()` still documents a tool this process did not load, and names the group
that turns it on.

---

## Write

| tool | |
|---|---|
| `note(title, content, domain, also, tags, review_after, source_ref)` | a fact, decision or finding |
| `anti_pattern(title, pattern, why_wrong, instead, domain, also, tags, review_after, source_ref)` | a trap, why it is one, and what to do instead |
| `reasoning(title, hypothesis, reasoning, result, revised_belief, next_time, domain, also, tags, review_after, source_ref)` | an analysis and what it settled |
| `checkpoint(title, intent, established, pursuing, open_questions, domain, also, tags)` | where the work stands, before a pause |

Every writer also takes `session`, which is stamped automatically when omitted.
See [Memory types](Memory-types).

## Tasks

| tool | |
|---|---|
| `task(title, goal, items, domain, also, tags)` | open a task: a goal and one item per line |
| `task_item(uid, item, state, comment, related)` | move one item (`todo` `doing` `done` `dropped`), comment on it, link memories |
| `task_add(uid, items)` | append items; reopens a closed task |
| `task_comment(uid, body, item)` | comment on the task, or on one item |

See [Tasks](Tasks).

## Read

| tool | |
|---|---|
| `pulse(domain)` | **session warm-up**: latest checkpoint in full, pending counts, pins, what to read next, and a census of the scope |
| `pending(domain, type, limit, offset, pinned)` | what is open: counts per category, or one category's headers |
| `search(query, domain, type, limit)` | keyword search over title, content, tags and domain |
| `recall(query, domain, limit)` | the same, over notes only |
| `get_memory(uid)` | one record in full: edit history, relations, diagrams that reference it |
| `list_by_domain(domain, type, limit, subtree, status)` | newest first, scoped to a path |
| `list_recent(type, domain, limit, subtree)` | newest first, whole project |
| `timeline(uid, query, before, after, domain, type)` | what was written either side of one memory |
| `get_relations(uid)` | its edges, in and out |
| `list_domains()` | the domain tree with counts |
| `list_projects()` | the projects, and which one is active |
| `get_diagram(uid, format)` | a diagram as SVG, mermaid, text or JSON |
| `help(command)` | documentation, from the code |

## Edit and organize

| tool | |
|---|---|
| `edit_memory(uid, new_content, note, mode, source_ref, title, tags)` | correct (`mode="replace"`) or extend (`mode="append"`); the old version is kept |
| `set_confidence(uid, confidence)` | `unverified`, `confirmed` or `contradicted` |
| `link_memories(from_uid, to_uid, relation_type, note)` | `supersedes`, `relates_to`, `contradicts` or `links_to` |
| `also_domain(uid, domain)` | cross-list into one more path |
| `unfile_domain(uid, domain)` | drop one cross-listing |
| `forget(uid, reason, superseded_by)` | archive (reversible) |

## Diagrams *(group `diagrams`)*

| tool | |
|---|---|
| `diagram(title, nodes, edges, summary, domain, also, tags, kind, review_after, source_ref)` | document a routine as a graph |
| `diagram_node(uid, key, label, shape, note, delete)` | add, patch or remove a step |
| `diagram_edge(uid, from_key, to_key, label, delete)` | add, relabel or remove a wire |
| `diagram_link(uid, node_key, target_uid, relation_type, delete)` | attach a memory to a step |
| `diagram_jump(uid, node_key, peer_uid, peer_node, label, delete)` | continue a step into another flow |
| `diagram_relayout(uid)` | recompute positions |

See [Diagrams](Diagrams).

## Curation *(group `curation`)*

| tool | |
|---|---|
| `optimize_scan(domain, type, since, include_archived, limit, offset, full)` | dump the corpus to plan a pass |
| `optimize_stage(suggestions, note)` | stage suggestions for a person to review |
| `optimize_runs()` / `optimize_status(run_id)` | what was staged, and what was decided |
| `dedup_scan(domain, type, threshold, limit)` | likely-duplicate pairs |
| `get_domain_case()` / `set_domain_case(mode)` | the casing policy |
| `move_to_project(target, uids, domain, dry_run, create)` | carry memories into another project |
| `purge_memory(uid, confirm_phrase)` | delete for good; needs `"DELETE <uid>"` |

See [Curation](Curation).

## The `warm_up` prompt

Besides tools, the server offers one MCP prompt, `warm_up(domain)`. A prompt is
invoked by the person, not the agent; hosts that surface prompts show it as a
command. It returns the same brief the session-start hook emits.
