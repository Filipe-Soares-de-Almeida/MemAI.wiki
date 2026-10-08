# Dashboard

`memai-admin` serves a local web dashboard over the active project — the place
where a **person** reads, edits, triages and curates what the agents wrote.

```sh
memai-admin              # http://127.0.0.1:8888 (run-admin.bat on Windows)
memai-admin --status     # where it is running
memai-admin --stop       # stop it
memai-admin --port 8890  # another port
```

It is shared: every MCP server asks whether one already answers before
starting another, and it outlives the session that opened it. Set
`MEMAI_ADMIN_AUTOSTART=1` in the server's `env` block to have the first
session open it. See [Configuration](Configuration).

## The views

### Health

![Health view](images/dashboard-health.png)

The state of the store at a glance: the confidence split, a **health index**
out of 100 and the **symptoms** pulling it down, each with a button that goes
straight to the fix.

| axis | share of active memories that are… |
|---|---|
| curation | confirmed by a person |
| connectivity | related to at least one other memory |
| freshness | not past their review date, and not left unverified for 90 days |
| organization | titled, tagged beyond their type, and filed in a domain |

Below that: open tasks, activity over time, and confidence per type.

### Memories

![Memories view](images/dashboard-memories.png)

Search and filter by type, domain, status and confidence; select rows to edit
or archive several at once, or send them to another [project](Projects).
Opening a row shows the full **record**: content with its edit history and
line-level diffs, metadata, confidence, [pin](Curation#pins), relations, and
archive or permanent delete. A [task](Tasks) opens as its checklist, with its
notes.

### Graph

![Graph view](images/dashboard-graph.png)

The memories and their relations, laid out by force or with domains as nodes.
Filter by domain, type and status, drag and zoom, click a memory to open it,
and switch on link mode to relate two of them.

### Diagrams

Every documented flow, and a canvas editor for one: add and wire steps, drag
the arrangement, attach memories to a step, jump to another flow, export
mermaid. See [Diagrams](Diagrams).

### Domains

The domain tree with filed, subtree and cross-listed counts. Move, rename,
merge, archive or delete a path (its subdomains go with it), set the casing
policy, and catch siblings that differ only by spelling. See [Domains](Domains).

### Optimization

![Optimization view](images/dashboard-optimization.png)

Curation runs an agent staged, on a calendar. Open a day, see each suggestion
as before and after, and apply, reject or undo it. See [Curation](Curation).

### Maintenance

| tab | what is there |
|---|---|
| Backups | take, rename, restore and pin backups; zip old ones by month, by week or under a name |
| Storage | file size and free pages, compaction, rendered-diagram retention, repairs (keyword index rebuild, broken references) |
| Sections | typed bodies that could not be read into their fields |
| Duplicates | a scan for memories that say the same thing; the verdict is yours |
| Log | everything that happened to the store: edits, status changes, curation |
| Reminders | the [warden](Hooks-and-the-warden#the-warden) and the task reminder: on/off and interval |
| Interface | animations (kept in this browser) |

### Releases

The version mark in the top bar opens the release history, with the running
version marked and anything newer at the top. **Check now** asks GitHub
immediately; **Check every** sets how often it is asked. See [Updating](Updating).

## Safety

The dashboard has **no login**, so it binds to loopback only and refuses
cross-origin requests: another page in your browser cannot post to it. Passing
`--host` with anything but loopback serves the whole store to anyone who can
reach the port, and it prints a warning saying so.

The UI ships in English and Brazilian Portuguese; pick the language in the top
bar.
