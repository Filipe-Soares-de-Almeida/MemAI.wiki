# Tasks

A **task** is a goal plus a checklist. It is how work reaches the next session:
open tasks come first in every brief, and a task closes itself once its items
are settled.

![A task in the dashboard](images/dashboard-task.png)

## Open one

```python
task(
    title="Move billing webhooks to the idempotent handler",
    goal="Every billing webhook is deduplicated by event id.",
    items="Key charge.succeeded by event id\n"
          "Cover refunds and disputes\n"
          "Remove the charge-id lookup",
    domain="acme/checkout/billing",
)
```

One item per line. Items get stable keys — `i1`, `i2`, `i3` — that are never
reused.

## Work it

```python
task_item(uid, "i1", state="done", comment="Handler keys off the event id.",
          related=note_uid)                 # link the memory that explains it
task_item(uid, "i2", state="doing")
task_add(uid, "Document the replay queue")  # more items; reopens a closed task
task_comment(uid, "Disputes need their own queue?")         # on the task
task_comment(uid, "Waiting on the provider's docs", item="i2")  # on one item
```

## Briefs that stay out of search

A task note belongs to the task, not to the memory set: it never comes back in
a search, and only `task_read` returns it. It is where an item's brief goes —
the context, the files, the steps, when it counts as done — or a rule several
items share.

```python
task_note(uid, title="Replay queue: what done means",
          body="Replays are idempotent and survive a restart.", items="i4")
task_note(uid, title="Shared rule", body="Never call the provider twice.")  # whole task
```

A long task is read in pages. `get_memory(uid)` returns the goal and counts,
and `task_read` returns one collection at a time:

```python
task_read(uid, "items")                 # each item with its state and counts
task_read(uid, "notes", item="i4")      # the notes on one item
task_read(uid, "comments")              # the task's own comments
```

Follow `next_offset` until it is absent.

## How it moves

Each item is `todo`, `doing`, `done` or `dropped`. The task follows its items:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> open
    open --> completed: all items settled, one or more done
    open --> cancelled: every item dropped
    completed --> open: an item reopened or added
    cancelled --> open: an item reopened or added
```

A closed task is archived like any other memory. To list finished ones:

```python
list_by_domain("acme/checkout", type="task", status="archived")
```

## Finding and reminding

- `must_read(domain, type="task")` lists the open tasks of a scope, with
  progress (`done/total`) and the items in progress.
- The `guard` hook notes every domain a session names in its memai calls. At the
  end of a turn the `stop` hook asks the agent to update the open tasks of
  those domains — at most once every 30 minutes, and only when there are some.
  A session that named no domain is not asked.
- The reminder can be turned off, and its interval changed, under
  **Dashboard → Maintenance → Reminders**.

In the dashboard a task opens as a checklist: change an item's state, add or
delete items, comment, link memories to a single item, and read or edit its
notes.
