# Tools

Every MCP tool the server offers — 43 in all, in three groups. Each tool's
description is read from its docstring, so it documents the code that runs: a
paragraph that opens with a parameter's name becomes that parameter's
description in the input schema. Every tool also declares what a call does to
the store as MCP annotations — read-only, destructive, idempotent — and none of
them reaches beyond the local store.

## Tool groups

Every tool's schema is sent with every request, whether the session uses it or
not. `MEMAI_TOOLS` picks the groups to publish; `core` is always on.

| `MEMAI_TOOLS` | tools | schema cost per request (approx.) |
|---|---|---|
| `full` *(default)* | 43 | ~16k tokens |
| `core,curation` | 37 | ~14k tokens |
| `core,diagrams` | 34 | ~14k tokens |
| `core` | 28 | ~11k tokens |

## Pages

No result runs past 40,000 characters. A listing, a long record or a big
diagram comes back one page at a time: when a result carries `next_offset`,
pass it as `offset` to the same call for the next page, and stop when it is
absent. `get_memory` returns a record's fields and counts, and its `next` names
the call that pages each part — relations, edit history, a long body, a task's
items.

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
| `task(title, goal, items, domain, also, tags, session)` | open a task: a goal and one short item per line |
| `task_item(uid, item, state, comment, related, text, expect, delete)` | move one item (`todo` `doing` `done` `dropped`), comment on it, link memories, rename it; or delete it, given its current text |
| `task_add(uid, items)` | append items; reopens a closed task |
| `task_comment(uid, body, item)` | comment on the task, or on one item |
| `task_note(uid, title, body, items, note_id, delete, goal, context, steps, pitfalls, done_when, depends_on, extra_info)` | a note owned by the task: one item's brief, or a rule its items share |
| `task_read(uid, part, item, offset)` | one page of a task's `items`, `notes`, `comments` or an item's `links` |

See [Tasks](Tasks).

## Read

| tool | |
|---|---|
| `pulse(domain, offset)` | **session warm-up**: latest checkpoint in full, what is open, pins, what to read next, and a census of the scope |
| `must_read(domain, type, limit, offset, pinned)` | what is open: counts per category, or one category's headers |
| `search(query, domain, type, limit, offset)` | keyword search over title, content, tags and domain |
| `recall(query, domain, limit, offset)` | the same, over notes only |
| `get_memory(uid, edits_offset, content_offset)` | one record: its fields, and counts of what links to it |
| `list_by_domain(domain, type, limit, subtree, status, offset)` | newest first, scoped to a path |
| `list_recent(type, domain, limit, subtree, offset)` | newest first, whole project |
| `timeline(uid, query, before, after, domain, type)` | what was written either side of one memory |
| `get_relations(uid, part, offset)` | its edges, in and out, and the diagrams that reference it |
| `list_domains(offset)` | the domain tree with counts |
| `list_projects()` | the projects, and which one is active |
| `get_diagram(uid, format, offset)` | a diagram as SVG, mermaid, text or JSON |

## Edit and organize

| tool | |
|---|---|
| `edit_memory(uid, new_content, note, mode, source_ref, title, tags, goal)` | correct (`mode="replace"`) or extend (`mode="append"`), or rewrite a task's `goal`; the old version is kept |
| `set_confidence(uid, confidence)` | `unverified`, `confirmed` or `contradicted`; a contradicted memory sorts last and drops out of `must_read` and `pulse` |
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
| `optimize_runs(offset)` / `optimize_status(run_id, offset)` | what was staged, and what was decided |
| `dedup_scan(domain, type, threshold, limit, offset)` | likely-duplicate pairs |
| `get_domain_case()` / `set_domain_case(mode)` | the casing policy |
| `move_to_project(target, uids, domain, dry_run, create)` | carry memories into another project |
| `purge_memory(uid, confirm_phrase)` | delete for good; needs `"DELETE <uid>"` |

See [Curation](Curation).

## The `warm_up` prompt

Besides tools, the server offers one MCP prompt, `warm_up(domain)`. A prompt is
invoked by the person, not the agent; hosts that surface prompts show it as a
command. It returns the same brief the session-start hook emits.
