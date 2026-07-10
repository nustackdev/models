# The store

What the compile phase stores, and how you read it.

## Only the decoration is stored

The structure is already there. The description is a complete, walkable Term DAG, held by reference - kind, payload, and children are read straight off the Term, never copied.

The thing compile produces that did not exist before is **attribute values**, and the **per-node thunks** built on top of them. Both go into the Program as columns indexed by `nid`:

```
attrs[name][nid]    -> attribute value
thunks[nid]         -> the sync thunk
athunks[nid]        -> the async thunk
```

`declared` attributes are not in `attrs` - they are schema constants, read off the class. `attrs` holds the computed flavors: synthesized and inherited.

So a Program is exactly: **a reference to the Term, the structural index, the attribute columns, and the thunk columns.** Nothing else.

## The columns are the memo

A computed value is produced once, during compile, and written into its column. Every later read is a list index. `compile()` forces every attribute on every node, so when the call returns, every column is full and every read is a lookup.

## Point reads

`program.attr(path, name)` gives the value at one node. This is the everyday access: a rule reading another attribute, a metaprogram inspecting a node. The hot path skips the path indirection and reads `program.attrs[name][nid]` directly.

That is the only access shipped. A relation-style query API (filter rows by name, subtree, predicate) is possible on top of the columns and will land when a caller needs it; until then it stays out.

## Why columns, not fields on nodes

Structure and decoration are kept apart. The structure is the immutable, shared description; bolting computed values onto Term objects would mean a shared node carries one occurrence's decoration into another's. Keying the decoration by `nid` (and by `path` via `id_of`) instead gives every occurrence of a shared Term its own independent values, leaves the description untouched, and lets the whole decoration sit as flat columns.
