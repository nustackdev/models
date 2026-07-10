# Concepts

The four first-class things in Nu. Each owns a distinct axis. Everything else is a specialization or an internal of one of these.

## Term

Immutable construction node. Children (tuple of Terms) and payload (per-kind data). No behavior beyond holding structure and a per-node `compile` / `acompile` hook that emits the node's thunk. Positionless: the same Term can appear at multiple sites. Atoms are Terms.

Deep dive: [../06-engine/01-term.md](../06-engine/01-term.md).

## Context

Per-call domain state. Two axes, intentionally fused: an env (typed fabric bindings: Storage, View, RPC, ...) and a store (flat key-value `attrs` that Refs read and write). Standard operational semantics splits these; Nu fuses them because Refs unify naming and addressing - the same Ref can name a fabric binding or a stored value. This fusion is what makes the interaction model possible.

Lookup mechanics: [02-context-protocol.md](02-context-protocol.md).

## Program

The runnable form of a Term. The compile phase emits it: a Term tree (by reference) plus three flat columns indexed by `nid`:

- **index** - `terms`, `children`, `parent_id`, `path_of`, `id_of`. Given by the Term's shape.
- **attrs** - `attrs[name][nid]`, one column per computed attribute.
- **thunks** - `thunks[nid]`, `athunks[nid]`. Closures emitted from each Term's `compile` / `acompile` hook, capturing child thunks.

Built once, queried and driven many times. The columns let an atom inspect its children's, its own, or its parent's properties at any layer (eval, validation, rewrite). Path-keying matters: shared Terms carry no decoration of their own; the same Term at two positions gets two attribute rows.

Deep dive: [../06-engine/06-store.md](../06-engine/06-store.md).

## Runtime

The per-call execution environment. Holds the Program being driven, the Context being transformed, and the execution machinery the call needs (resource budget; future: cancellation, deadlines, tracing).

Atoms receive a Runtime indirectly: their compiled thunk takes one. From it the closure reaches for whatever it needs:

- the Program (to read attribute columns at any nid)
- the Context (to read and mutate state)
- machinery (to fan out, gate concurrency, etc.)

Machinery is internal to Runtime, not first-class. Budget is the first such piece; more land as the language grows.

*Note:* Runtime here is per-call and disposable, not the long-lived RTS the word usually denotes. Read it as "the runtime of one call."

## Atom contract

Two hooks per Term: a one-pass `compile` / `acompile` at compile time, and an optional fallback `eval` / `aeval` at run time.

```python
def compile(self, nid, children) -> Callable[[Runtime], object]: ...
def acompile(self, nid, children) -> Callable[[Runtime], Awaitable[object]]: ...
```

`children` is a tuple of the precompiled child thunks. The override captures them in its returned closure and calls them directly, so the hot recursion runs closure-to-closure with no dispatch hop. Atoms that haven't adopted compile fall back to the default thunk that calls `self.eval(rt, nid)`.
