# Attributes

Nu runs on the attribute engine. Every Nu concern - structure, effects, cardinality, sync/async, exec order, algebra - becomes an attribute on a Term. The engine topologically sorts the attributes by dependency, evaluates them over a tree, and the rules read the results.

This doc is the bigger picture: the full attribute set, what each one is, and how its value arises.

## How a value arises

Every attribute has one of three flavors. The flavor says where its value comes from, not what it means.

- **declared** - a constant the kind fixes. A `ScalarQuery` declares `cardinality = SCALAR` and that never changes.
- **synthesized** - folded bottom-up over a subtree. A node's value is computed from its children's values.
- **inherited** - threaded top-down from the root. A node's value is handed down by its parent.

## The attributes

Sixteen attributes across six concerns.

### structure

| Attribute | Flavor | What it is |
| --------- | ------ | ---------- |
| `sort` | declared | the kind's structural category in the sort taxonomy |
| `structural` | declared | a `frozenset[int]` of slot indices that hold address structure, not a value to evaluate |

`sort` places the kind in the taxonomy. `structural` marks the slots a kind fills with address *structure* rather than a value - the parent chain of a hierarchical Ref, the source of a reactive subscription. A structural slot is never evaluated at run: the atom resolves it into an address specially. It is not an effect and not a mutation - because the slot is never evaluated, no READ arises to suppress. It is orthogonal to `mutates`: a slot is a plain value slot (the default), a mutation slot, or a structural slot, never two at once. Every generic pass - effect walk, load annotation, inline - consults `structural`, leaves those slots unevaluated, and still recurses into them. Default empty; most kinds declare nothing. See [02-effects.md](02-effects.md).

### effects

| Attribute | Flavor | What it is |
| --------- | ------ | ---------- |
| `mutates` | declared | a `frozenset[int]` of the slot indices the kind writes to |
| `composition_effects` | synthesized | every `(Ref, Effect)` pair the subtree carries |

A kind declares `mutates`, nothing more: which slots it writes to. That is mutation intent, a fact in its own right, not an effect. The effect is read off it - pair a Ref with how it gets used: a Ref in a mutation slot is a WRITE, a Ref in any other slot is a READ, a non-Ref is nothing. So `mutates` (declared per-slot intent) and `composition_effects` (the synthesized union over the subtree) are two different things, the second computed by looking at the first. See [02-effects.md](02-effects.md).

### cardinality

| Attribute | Flavor | What it is |
| --------- | ------ | ---------- |
| `cardinality` | declared | the kind's fixed yield |
| `child_cardinality` | synthesized | the cardinality of the node's child |

Every kind declares its `cardinality` outright - a `ScalarQuery` is `SCALAR`, a `StreamQuery` is `STREAM`, a `Command` is `VOID` (it yields nothing), a `Span` is `TRANSPARENT` (it yields whatever its child yields). `child_cardinality` is the one synthesized half, and it earns its name: it literally says "my child's cardinality." A `TRANSPARENT` kind reads it to know what it actually resolves to, and the scalar-stream law reads it to catch a scalar consumer fed a stream.

### sync/async

| Attribute | Flavor | What it is |
| --------- | ------ | ---------- |
| `requires_async` | declared | the atom contains an async operation; must run on a loop |
| `async_affinity` | declared | the atom is appropriate in an async context |
| `has_async_only_atom` | synthesized | the subtree contains an async-only atom |
| `has_sync_only_atom` | synthesized | the subtree contains a sync-only atom |
| `on_loop` | inherited | this node is dispatched on the event loop |

Two declared bools fix a kind's relationship to async. `requires_async` is true when the atom contains an async operation and so must run on a loop (`HttpFetch`). `async_affinity` is true when the atom is appropriate in an async context - fast and harmless there (`Add`); false when it would block a loop (`TimeSleep`). The three real cases fall out:

| Kind | `requires_async` | `async_affinity` | meaning |
| ---- | ---------------- | ---------------- | ------- |
| `Add` | false | true | runs anywhere |
| `HttpFetch` | true | true | async-only |
| `TimeSleep` | false | false | sync-only, async would block |

`requires_async = true` with `async_affinity = false` is the one impossible combo - a one-line law. Sync affinity is never declared: it is just `not requires_async`.

The two synthesized folds carry what a subtree forces. `has_async_only_atom` folds `requires_async` - it is the model's "needs a loop." `has_sync_only_atom` folds `not async_affinity` - a subtree holding an atom that only makes sense in sync. `on_loop` is the per-node decision, threaded down from the root and re-resolved per child at a parallel Flow.

### exec order

| Attribute | Flavor | What it is |
| --------- | ------ | ---------- |
| `exec_order` | declared | whether a Flow runs its children in sequence or in parallel |

A Flow kind declares its `exec_order`. It could be inferred from the algebra later, but for now it is declared directly - see [05-exec-order.md](05-exec-order.md).

### algebra

| Attribute | Flavor | What it is |
| --------- | ------ | ---------- |
| `commutative` | declared | the kind's children may be reordered |
| `associative` | declared | same-kind nestings may be regrouped |
| `idempotent` | declared | running the kind twice equals running it once |
| `deterministic` | declared | the same input yields the same output |

Each kind declares the algebraic properties it holds; undeclared means false, the engine never speculates. These are per-atom for now - a synthesized subtree fold comes later. `commutative` also takes the conditional value `if-independent` (a kind like `Sequential` commutes only when its children are independent). Independence and purity are not declared here - they are read off the effect set (see Derived facts).

## Value types

| Type          | Members                                                        |
| ------------- | -------------------------------------------------------------- |
| `Sort`        | the sort taxonomy (Ref, ScalarQuery, Command, Flow, Span, ...) |
| `Effect`      | `READ`, `WRITE`                                               |
| `Cardinality` | `SCALAR`, `STREAM`, `VOID`, `TRANSPARENT`                      |
| `ExecOrder`   | `SEQUENTIAL`, `PARALLEL`                                       |


The sync/async concern uses plain bools - no enum.

## Derived facts, not attributes

Some properties are read straight off the attributes above, so none is stored:

- **purity** - `composition_effects` is empty.
- **observability** - `WRITE` is in `composition_effects`.
- **independence** - two subtrees' tracked effects share no Ref's fabric.
- **sync affinity** - `not requires_async`.
- **has-command** - folds out of observability; a Command always carries `WRITE`.
