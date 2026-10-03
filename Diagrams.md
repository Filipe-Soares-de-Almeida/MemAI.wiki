# Diagrams

A **diagram** documents a routine start to end as a graph of steps. Each step
is its own object: it can carry a note with the reasoning, and other memories
can be attached to it. That makes a diagram the index of its domain rather than
one more wall of prose.

![A diagram in the dashboard](images/dashboard-diagram.png)

## Write one

```python
diagram(
    title="Billing webhook handling",
    domain="acme/checkout/billing",
    summary="What happens to a webhook from delivery to booking.",
    nodes=[
        {"key": "recv", "label": "Webhook delivered", "shape": "start"},
        {"key": "seen", "label": "Event id already seen?", "shape": "decision"},
        {"key": "skip", "label": "Answer 200, do nothing", "shape": "end"},
        {"key": "book", "label": "Book the order", "shape": "step",
         "note": "Keyed by event id, never by charge id."},
        {"key": "done", "label": "Answer 200", "shape": "end"},
    ],
    edges=[
        {"from": "recv", "to": "seen"},
        {"from": "seen", "to": "skip", "label": "yes"},
        {"from": "seen", "to": "book", "label": "no"},
        {"from": "book", "to": "done"},
    ],
)
```

| rule | |
|---|---|
| shapes | `start`, `step`, `decision`, `io`, `end` |
| start | exactly one, and every node must be reachable from it |
| cycles | allowed — a retry loop is a real flow |
| labels | say what happens at the step, nothing more; the *why* goes in `note` |

## Edit it a piece at a time

| call | does |
|---|---|
| `diagram_node(uid, key, label, shape, note, delete)` | add, patch or remove one step |
| `diagram_edge(uid, from_key, to_key, label, delete)` | wire two steps, relabel or remove the wire |
| `diagram_link(uid, node_key, target_uid)` | attach a note, pitfall or reasoning to one step |
| `diagram_jump(uid, node_key, peer_uid, peer_node)` | continue a step into another flow |
| `diagram_relayout(uid)` | recompute the stored positions |

Node positions are stored, so every reader sees the same picture and an
arrangement made by hand in the dashboard stays.

## Read it back

`get_diagram(uid, format=…)`:

| format | use it to |
|---|---|
| `svg-interactive` | **show** it — the dashboard's drawing in a pan/zoom shell |
| `svg` | attach or link it as a file |
| `mermaid` | paste it somewhere portable; loses the stored arrangement |
| `text` | read the prose version the search index sees |
| `json` | reason over it — the full graph, notes and links |

Both SVG formats write a file under `MEMAI_HOME/renders/` and return its path.
Renders are a cache; old ones are swept per the retention setting in
**Maintenance → Storage**.

The diagram tools are in the `diagrams` tool group (`get_diagram` is in
`core`); see [Tools](Tools#tool-groups).
