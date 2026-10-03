# Domains

A memory's `domain` is a **path**, outermost scope first. Every read that takes
a domain covers everything under it, so one call asks about a whole product or
exactly one routine depending on how much of the path it gives.

```text
acme                         ← pulse("acme") covers all of it
├── checkout
│   ├── billing              ← pulse("acme/checkout/billing") covers only this
│   └── cart
└── search
    └── indexer
```

## Rules of thumb

- **File a memory as deep as the fact is specific.** A note about one routine
  goes on the routine; it still answers a read of the module above it.
- **Reuse a path exactly as it exists.** `list_domains()` shows the tree. Under
  the default casing policy (`preserve`), `Acme/Billing` and `acme/billing`
  are two different domains.
- **Give the deep end when that is all you have.** `list_by_domain("billing")`
  finds `acme/checkout/billing`. A name that sits in several branches covers
  all of them.

## Belonging to more than one subject: `also`

The path says where a memory **lives** — one parent chain. `also` says which
subjects it is **part of**, and those can cut across the tree.

```python
note(..., domain="acme/checkout/billing", also="acme/flows/refund")
```

Now every read scoped to `acme/flows/refund` returns it too, without moving
it. Several routines can each be a step of one end-to-end process, and none of
them has to be the parent of the others.

| | `domain` | `also` |
|---|---|---|
| how many | exactly one | any number |
| renaming a path | moves it | retargets the membership |
| add / remove | `edit` from the dashboard, `redomain` in curation | `also_domain(uid, path)` / `unfile_domain(uid, path)` |

A path that the memory's own domain already sits under is dropped as redundant.
A path can exist only as cross-listings — an end-to-end flow whose every step
lives somewhere else — and it is a scope like any other.

## Reading the tree

`list_domains()` returns one row per level with:

| field | counts |
|---|---|
| `own` | memories filed exactly here |
| `subtree` | memories filed here or anywhere below |
| `also` / `subtree_also` | memories cross-listed here, counted apart so the tree never totals more than the store |

## Casing policy

`get_domain_case()` / `set_domain_case(mode)` read and set a store-wide policy:
`preserve` (default), `lower` or `upper`. Under `lower` or `upper` a domain is
folded on the way in and on every read, so any spelling finds the same rows. A
path that breaks the policy is adjusted on write, never rejected.

The **Domains** view in the [dashboard](Dashboard) moves, renames, merges and
archives paths, and flags siblings that differ only by spelling
(`acme/Cache` vs `acme/cache`).
