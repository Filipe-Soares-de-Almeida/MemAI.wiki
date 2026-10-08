# Curation

A memory about code is true until the code changes, and nothing in a store
notices that by itself. Curation is how the store stays worth reading:
**an agent proposes, a person decides.**

```mermaid
flowchart LR
    scan["optimize_scan<br/>agent reads the corpus"] --> check["checks claims<br/>against live facts"]
    check --> stage["optimize_stage<br/>suggestions staged"]
    stage --> review{"you, in the dashboard<br/>Optimization view"}
    review -- apply --> store[(store)]
    review -- reject --> drop([discarded])
    store -. undo .-> review
```

## Confidence

Every memory has a `confidence`, separate from whether it is active:

| value | means | effect |
|---|---|---|
| `unverified` | nobody has checked it yet (default) | none |
| `confirmed` | the evidence turned up and it holds | counts toward the health index |
| `contradicted` | it was checked and does not hold | sorts behind everything that still holds, but stays findable so it is not written again |

Set it with `set_confidence(uid, …)`, or triage it in the dashboard record.

## Review dates

`note`, `anti_pattern`, `reasoning` and `diagram` take two optional fields:

- **`review_after`** — a date, or a span like `90d`: the writer's estimate of
  when the claim stops being safe to trust unchecked.
- **`source_ref`** — what to check it against: a file, a table, a URL.

Leave both empty unless you mean them. Once a date passes, `pulse()` reports it
in `scope.stale`, the health view lists it under *Past their own review date*,
and a curation pass rechecks it and pushes the date out.

## Pins

A person can **pin** a memory as mandatory reading, from its record in the
dashboard:

| pin | read by |
|---|---|
| every domain | every session in the project |
| this domain | sessions working in its domain, its subdomains, or a path it is cross-listed in |

`pulse()` and `must_read()` count pins in scope, the session brief counts the
global ones, and an agent lists them with `must_read(type=…, pinned=True)` and
opens every one before acting.

## Duplicates

- **At write time** — a writer returns `similar` when the store already holds
  something close, while the agent still has the context to act on it.
- **On demand** — `dedup_scan()` lists likely-duplicate pairs by text overlap.
  It finds near-identical text, not paraphrases.
- **In the dashboard** — **Maintenance → Duplicates** is a review queue.

## A curation pass

1. **`optimize_scan`** dumps the corpus compactly: curation fields, relations,
   duplicate hints, domain spelling clusters, flat domains that could become a
   tree, verifiable `anchors` (paths, URLs, identifiers) and how often each
   memory was read back. `since` limits it to what changed since the last pass.
2. The agent **checks claims against live facts** — the code, newer memories,
   the web.
3. **`optimize_stage`** writes the suggestions to a run. Nothing is applied yet.
4. **You review them** in the dashboard's **Optimization** view: apply or reject
   one at a time or in groups. A backup is taken before the first apply, and
   every applied change can be undone.

| suggestion kind | does |
|---|---|
| `compact`, `reword` | rewrite the body |
| `retitle`, `retag` | rename, retag |
| `redomain`, `crosslist` | refile, or set the `also` paths |
| `set_confidence`, `review` | change confidence, move the review date |
| `link`, `merge` | connect two memories, or fold one into the other |
| `distill` | write one new memory out of several and archive the sources |
| `archive` | retire a memory (reversible) |
| `unleak` | strip a broken tool call's markup out of a field |

Destructive kinds (`archive`, `merge`, `distill`, `set_confidence=contradicted`)
are refused unless the suggestion says what was verified.

> [!TIP]
> The bundled **`memai-maintenance`** skill runs the whole pass, with one skill
> per decision: `memai-checkpoints`, `memai-distill`, `memai-confidence`,
> `memai-link`. Ask the agent to "run the memory maintenance pass".

## Deleting

| call | effect |
|---|---|
| `forget(uid, reason, superseded_by)` | archive: out of default reads, content kept, reversible |
| `purge_memory(uid, confirm_phrase="DELETE <uid>")` | permanent: the row, its history and its relations |

The dashboard follows the same rule: archiving is the default, and a permanent
delete asks you to type the confirmation.
