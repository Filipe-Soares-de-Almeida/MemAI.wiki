# Storage

One project is one SQLite file in WAL mode. Every write is a transaction, so a
memory, its index entry and its links commit or roll back together. Nothing is
downloaded and nothing leaves the machine.

## Tables

```mermaid
erDiagram
    memories ||--o{ memory_domains : "also in"
    memories ||--o{ edits : "history"
    memories ||--o{ relations : "from / to"
    memories ||--o| tasks : "a task is"
    tasks ||--o{ task_items : "has"
    tasks ||--o{ task_notes : "briefs"
    memories ||--o| diagrams : "a diagram is"
    diagrams ||--o{ diagram_nodes : "has"
    optimization_runs ||--o{ optimization_suggestions : "stages"
```

| table | holds |
|---|---|
| `memories` | every memory: type, title, domain, tags, content, status, confidence, pin, review date, source reference, timestamps |
| `memories_fts` | the FTS5 keyword index over title, content, tags, domain and `also` paths, kept in step by triggers |
| `memory_domains` | the extra paths a memory is cross-listed in, one row each |
| `memory_sections` | the fields of a typed body (checkpoint, anti_pattern, reasoning), read out of its content |
| `section_migration` | typed bodies that do not read into their fields, waiting for a person |
| `edits` | the full history; every correction keeps the previous version |
| `relations` | typed edges: `supersedes`, `relates_to`, `contradicts`, `links_to` |
| `memory_usage` | how often each memory was read back, and how often a search found it |
| `diagrams`, `diagram_nodes`, `diagram_edges`, `diagram_node_links`, `diagram_jumps` | documented flows, their positions and what they point at |
| `tasks`, `task_items`, `task_item_links`, `task_comments` | task checklists |
| `task_notes`, `task_note_items` | a task's notes and the items each one briefs; not memories, so never searched |
| `optimization_runs`, `optimization_suggestions` | curation staged for review, with what each applied change replaced |
| `health_daily` | one health-index reading per day the dashboard was opened |
| `meta` | settings kept in the project: casing policy, reminders, retention |

## Design notes

- **`content` is the record.** A diagram's or task's content is generated from
  its graph or checklist, and a typed body's fields are read out of its
  content — never the other way round.
- **Usage never reaches ranking.** `memory_usage` tells a person curating which
  memories are dead weight. Ranking by it would bury the rarely needed memory
  that a store exists to keep.
- **Archive is a status, not a delete.** `forget()` sets `status = 'archived'`;
  only `purge_memory()` removes rows.
