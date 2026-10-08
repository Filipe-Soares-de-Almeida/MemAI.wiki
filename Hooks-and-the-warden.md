# Hooks and the warden

Reference for `memai-hook`: the events it answers, how it installs, the bundled
skills and the warden subagent. For the story of a session end to end, read
[How a session uses memory](How-a-session-uses-memory) first.

`memai-hook` opens the SQLite store directly — no MCP server has to be running.
It reads the host's hook payload on stdin and writes one JSON object on stdout.
**It never breaks a session:** no store, an unreadable one, a payload it cannot
parse — all exit 0 with no output. `guard` is the one exception, because
refusing a call is its job.

## Events

| event | Claude Code hook | what it does |
|---|---|---|
| `session-start` | `SessionStart` | emits the brief, and a note when a newer release exists |
| `guard` | `PreToolUse` (every tool) | holds a briefed session until `pulse()`/`must_read()`; records the domains its memai calls name; refuses a memai write whose required text never arrived |
| `stop` | `Stop` | checkpoint nudge, the open-tasks ask, the warden ask — each only when owed; refreshes the release cache |
| `pre-compact` | `PreCompact` | a reminder that what should outlive the context belongs in the store |
| `statusline` | *(status line)* | one plain line: `memai 128 mem \| acme/x100 \| cp 3h ago` |

### What the guard refuses

| case | result |
|---|---|
| a briefed session calls a tool before warming up | refused, up to 3 times; memai tools and `ToolSearch` always pass |
| a memai write is missing a required parameter | refused (exit 2) with every parameter it needs, in order |
| a parameter's text contains another parameter's tag source | refused: the call leaked into the body |
| an optional parameter worth having is missing (domain, tags, source_ref) | goes through, with a warning shown to the session |
| anything it does not recognise, or an error of its own | goes through untouched |

## Installing

```sh
memai-hook install                     # register the four events in ~/.claude/settings.json
memai-hook install --skills            # copy the bundled skills into ~/.claude/skills/
memai-hook install --agents            # copy the warden into ~/.claude/agents/
memai-hook install --check             # report; exit 1 unless every hook is current
memai-hook install --check --skills    # …and gate on the skills too
memai-hook install --print             # show what it would write, write nothing
memai-hook install --settings <path>   # write the block into another file
```

- memai's own entries are **replaced**, never appended; other hooks on the same
  event are left alone.
- An existing file is copied to `<name>.bak-<stamp>` first.
- The command is written as an absolute path with forward slashes, so a POSIX
  shell does not read Windows backslashes as escapes.
- `~/.claude/settings.json` is the only scope memai checks. A block written
  elsewhere with `--settings` is yours to keep current.

<details>
<summary><b>The block it writes</b></summary>

```json
{
  "hooks": {
    "SessionStart": [{ "hooks": [{ "type": "command", "command": "<venv>/memai-hook session-start", "timeout": 15 }] }],
    "PreCompact":   [{ "hooks": [{ "type": "command", "command": "<venv>/memai-hook pre-compact",   "timeout": 15 }] }],
    "Stop":         [{ "hooks": [{ "type": "command", "command": "<venv>/memai-hook stop",          "timeout": 15 }] }],
    "PreToolUse":   [{ "matcher": ".*",
                       "hooks": [{ "type": "command", "command": "<venv>/memai-hook guard",         "timeout": 10 }] }]
  }
}
```

</details>

### When the install falls behind

An install does not update itself. While no memai hook is registered, the MCP
server's instructions ask the session to offer `memai-hook install`. Once one
is, they stay quiet until something drifts — an event not registered, a
registered command missing from disk, an entry this version would write differently, or a
bundled skill or agent with an update waiting — and then name the command that
fixes it.

### Skill and agent states

Each install leaves a receipt (`.memai-skills.json`, `.memai-agents.json`) with
a hash per file, and `--check` reads every copy against it:

| state | means |
|---|---|
| `installed` | the bundled version is in place |
| `outdated` | untouched since install, and the bundle has moved on — **an update is waiting** |
| `edited` | someone changed it after install; left alone |
| `missing` | not there |

Only `outdated` is reported to sessions. Reinstalling takes the update and
keeps the local copy as `<name>.bak-<stamp>`.

## Flags

| flag | event | default |
|---|---|---|
| `--domain <path>` | `session-start`, `statusline` | the whole project |
| `--budget <chars>` | `session-start` | 2400 |
| `--quiet-minutes <n>` | `stop` — a write this recent means no nudge | 45 |
| `--warden-minutes <n>` | `stop` — overrides the dashboard's interval for one run | 20 |
| `--task-minutes <n>` | `stop` — overrides the task reminder's interval for one run | 30 |

The hook reads `MEMAI_HOME` from its own environment, which is not the MCP
server's `env` block. Set it where the host's hooks can see it if your store is
not at `~/.memai`.

## Bundled skills

| skill | teaches the agent to… |
|---|---|
| `memai-memory` | use the store: which tool to call when, domains, tags, review dates |
| `memai-maintenance` | run a whole curation pass and stage it for review |
| `memai-checkpoints` | decide which checkpoints are current and archive the rest |
| `memai-distill` | pull durable knowledge out of checkpoints, merge duplicates |
| `memai-confidence` | verify claims against live facts and set confidence |
| `memai-link` | build the relations graph without creating an edge twice |

## The warden

A subagent that consults the store on a session's behalf. It reads the turns
since its last run, searches the store, and reports **only** what bears on the
work — a pitfall being walked into, a decision about to be contradicted, a fact
about to be rediscovered. Most runs report nothing.

**How it runs.** Only the session can launch a subagent, so the `stop` hook
asks: once the interval has passed, it adds a line naming the warden, the
transcript and where to start reading. The session launches it in the
background and carries on; findings arrive as a task notification.

**When it is not asked:**

- it is switched off in **Maintenance → Reminders**
- the host sent no session id
- the warden is not installed
- the session started before it was installed — a host reads its agents once,
  at startup, so installing takes effect from the next session

**Cost and switch.** The warden spends tokens whether or not it finds anything,
so it has an on/off switch and an interval (20 minutes by default). Both are
stored per project and apply to every session using it.

> [!NOTE]
> **The warden needs the server named `memai`.** Its tool list names
> `mcp__memai__*` (and `mcp__MemAI__*`) literally. Under any other name it
> launches with no store to search, and its silence means nothing.
