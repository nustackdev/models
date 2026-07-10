# Context protocol

[01-model](../00-abstract/01-model.md) introduced Context as the binding to the world. This doc covers the lookup protocol underneath it: how a Ref or a Span finds the right resource at evaluation time.

The protocol has three dimensions: **type**, **tags**, **predicates**. Every binding and every lookup uses some subset.

## Why a protocol, not a dict

A Context that was just `dict[str, Any]` would fix the binding to a name. Real programs need more:

- one composition runs against several Shapes - the Storage binding for `OrderShape` differs from the one for `UserShape`.
- one Storage binding shards by site or path - which shard answers depends on a value computed at lookup time.
- a child Context extends a parent without polluting siblings - bindings narrow scope, they don't leak back up.

Context resolves these structurally. The lookup tells you not just *what* but *which one under these conditions*.

## Three dimensions

### Type

Primary key. Every binding and every lookup starts with a type.

```python
ctx = ctx.bind(Storage, rocksdb)
ctx.get(Storage)                      # -> rocksdb
```

The type is the kind of resource being asked for. Storage, View, Navigator, an API client, a Snapshot handle. The kind decides which fabric is touched.

### Tags

Scope refinements. Additional positional arguments to `bind` and `get`, frozenset semantics. More tags = more specific.

```python
ctx = ctx.bind(Storage, rocksdb)
ctx = ctx.bind(Storage, order_db, OrderShape)

ctx.get(Storage)                      # -> rocksdb
ctx.get(Storage, OrderShape)          # -> order_db
```

**Subset fallback.** If `ctx.get(Storage, OrderShape, Region)` finds nothing, Context tries `(Storage, OrderShape)`, then `(Storage, Region)`, then `(Storage,)`. The most specific match wins; the unscoped binding is the default.

Tags are values, compared by identity / equality. Common tags are Shape classes, region markers, lifecycle markers. Anything hashable.

### Predicates

Named guards on bindings. Callables passed as kwargs at `bind`, evaluated at `get` against caller-provided data kwargs. AND across predicates on one entry, OR across entries.

```python
ctx = ctx.bind(View, shard_a, Market,
               sharding=lambda site, path: site[0] < 16)
ctx = ctx.bind(View, shard_b, Market,
               sharding=lambda site, path: site[0] >= 16)

ctx.get(View, Market, site=(5,),  path=(...,))   # -> shard_a
ctx.get(View, Market, site=(20,), path=(...,))   # -> shard_b
```

Predicates encode conditional resolution at the binding site. The caller supplies data; Context finds the entry whose predicates accept it.

**Strictness.** When guarded entries exist for a `(type, tags)` pair and the caller supplies data, predicates decide. If none match, the lookup fails at that scope and falls back through smaller tag subsets. A guarded miss does not silently fall through to an unguarded entry at the same scope.

## Resolution order

```
get(type, *tags, **data)

  1. exact (type, tags):
       if guarded entries exist and data was supplied:
           return first whose predicates all match data
           if none match: skip this scope
       else:
           return direct entry if present
  2. subset fallback: try every smaller subset of tags
       (largest first, down to size 1), apply step 1 at each
  3. empty-scope fallback: try (type, ∅), apply step 1
  4. raise LookupError
```

Specificity wins. Predicates gate. Fallback is structural.

## Eager and lazy

Two binding modes, same protocol:

```python
ctx = ctx.bind(Storage, rocksdb)              # eager: value is held
ctx = ctx.lazy(Storage, lambda: open_db())    # lazy: factory runs on first get
```

Lazy bindings are factories that resolve once on first access and cache. Useful when constructing the resource is expensive or has side effects you want to defer until evaluation reaches that branch.

## Immutability

Every `bind` and `lazy` returns a new Context. The parent is unchanged. This is what lets a Span narrow Context for its body without leaking the narrowed bindings to siblings:

```python
Snapshot(body)
  # internally: ctx' = ctx.bind(Snapshot, handle)
  # body sees ctx'; everything outside the Span sees ctx
```

Internally the implementation is a shallow copy plus the new entry. Cheap. The price of the new entry; nothing else is duplicated.

## Attributes - the side channel

Alongside the typed binding registry, Context carries a flat mutable key-value store: `ctx.attrs`. Plain string keys, plain values.

```python
ctx.attrs["error"] = "timeout"
ctx.attrs["attempt"] = 3
```

Used by **AttrRef** - the simplest Ref shape, name-keyed lookup, no Shape, no parent chain. Convenient for short-lived primitives that don't earn a typed binding (loop counters, error markers, retry attempts).

`attrs` is mutable in place. The typed registry (`bind` / `get`) is immutable. Two different stores, two different use cases.

## Where the protocol shows up

- **Refs** resolve their fabric through `ctx.get`. `FabricRef(SolanaRpc)` is `ctx.get(SolanaRpc)`. `AttrRef("error")` is `ctx.attrs["error"]`. Shape-aware Refs walk a Shape and call `ctx.get(Navigator, shape)`.
- **Spans** narrow Context. `Snapshot` and `Transaction` `bind` their handle to the Context they pass to the body. The bracket lifecycle owns the entry; the body sees it through the standard `get` protocol.
- **`Provide` brackets** install a fabric for a body's duration. `Provide(cls, kwargs, body, *, tag=None, tags=(), predicate=None)` constructs `cls(**kwargs)`, calls its `setup(ctx)` / `asetup(ctx)`, `bind`s under the merged tags plus optional predicate, runs body, tears down LIFO on exit. `ProvideList` / `ProvideDict` are the fleet-index and keyed-fleet variants. The predicate reaches the same Context guard machinery described above - `Provide` is just the sugar for "bind a fabric for this scope".
- **`With` sequencer** stacks N peer brackets at one level: `With(a, b, c, body=X)` enters each bracket's `_open` in order (ctx accumulates), runs `X` against the final ctx, LIFO teardown on exit. Same shape as Python's `with A, B, C: body`. Eliminates the `Provide(a, kw, Provide(b, kw, Provide(c, kw, body)))` cascade when the peers don't nest semantically. Each bracket is used as a SPEC (its own `body` slot is ignored - `With` re-enters the `_open` / `_aopen` to accumulate ctx). Composes any `_LifecycleBracket`.
- **Strategy Flows** (`Parallel`, `Race`, `Gather`) consult `ctx` for the execution budget (thread pool, semaphores) - bound once at the top of `execute` / `aexecute`.

The protocol is uniform across all three. No special-case lookup paths.

## What the protocol does not do

- **No global state.** Every binding is on a Context value. Two evaluations with two Contexts don't see each other.
- **No name resolution beyond `attrs`.** The typed registry doesn't do string keys; that's `attrs`'s job.
- **No effect tracking.** Effects belong to the Nu tree (`(Ref, effect)` tuples - see [effects](../04-attributes/02-effects.md)). Context is the binding the effect lands on; it doesn't itself record what was done.

## What it buys

- **Same tree, different Context, different behavior.** The composition swaps backends, shards, snapshots without rewriting.
- **Conditional resolution at the binding site.** Routing logic lives in `bind`, not in `if` branches sprinkled across the program.
- **Specificity without inheritance machinery.** Tag subsets give per-Shape and per-region overrides without a class hierarchy of Contexts.
- **Scoped narrowing for free.** Spans bind into a new Context; the bracket scope and the binding scope are the same scope.
