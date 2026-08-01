# Effects

An effect is an **observable** interaction with Context. Nothing in Nu declares one. Kinds declare *mutation intent*; effects are synthesized by pairing a Ref with how it gets used. The declared attribute is `mutates`; the synthesized one is `composition_effects`.

## Mutation is not an effect

Mutating a Literal's in-memory value is a local change - visible only to the node, externally pure. That is not an effect. An effect is a change the outside world can observe, and the world is reached only through a Ref. So:

- mutation on a Ref -> a WRITE effect (the world sees it).
- mutation on a non-Ref (a Literal) -> a local change, no effect (only the node sees it).

This is the direct analogue of Haskell's `ST`: local mutation, externally pure, only the return escapes. It is why nothing in Nu declares an effect. A kind declares which of its slots it *mutates*; whether that mutation becomes an effect depends on whether a Ref lands in the slot.

## Two effects

| Effect  | Meaning                          | Mutates? |
| ------- | -------------------------------- | -------- |
| READ    | materialize a value from Context | no       |
| WRITE   | transform Context                | **yes**  |

An atom or composition with no effects is **pure**. Determining an address is a prerequisite of a READ or WRITE, never a tracked effect of its own. A slot that holds only address structure - a hierarchical Ref's parent, a subscription's source - is marked `structural` and never evaluated, so it carries no effect at all. `structural` lives outside the effect system: it is a structure-concern attribute (see [00-attributes.md](00-attributes.md)), not a third effect kind. The ongoing nature of a subscription is a property of the kind, not a separate effect.

## Declared: mutation intent

A kind declares `mutates` - a `frozenset[int]` of the slot indices it writes to. Nothing else effect-related is declared.

```python
class Store(Command):
    mutates = frozenset({0})       # slot 0: write target; slot 1: value to store

class Copy(Command):
    mutates = frozenset({1})       # slot 0: value source (may be a Ref); slot 1: write target

class Swap(Action):
    mutates = frozenset({0})       # slot 0: write target; yields the prior value
```

`mutates` mirrors `param_slots`: a frozenset of indices, no values. (It replaces the old `own_effects` `{slot: Effect}` map. With READ synthesized and RESOLVE gone, the declared value was always WRITE, so the map collapses to a set.)

## Synthesized: composition_effects

Walk each `(slot, child)` edge. A Ref child becomes one effect tuple unless its slot is structural; a non-Ref child contributes nothing:

- Ref child in a **mutation slot** (index in `mutates`) -> `(ref, WRITE)`.
- Ref child in a **structural slot** (index in `structural`) -> nothing. The slot is never evaluated, so no effect arises.
- Ref child in **any other slot** -> `(ref, READ)`. This is the dual role: a Ref self-yields the value at its address.
- **non-Ref child** -> no effect tuple.

Then union the children's `composition_effects` - including the children of a structural slot. `structural` excludes the Ref in that slot, not the value reads nested inside its subtree: a Ref used as a dynamic key deep in a parent chain is still collected as a READ.

A mutation slot tracks WRITE only - never READ as well. WRITE on a fabric already conflicts with everything on it, so a redundant READ on the same Ref would add nothing.

### Effect tuples

A bare effect doesn't say enough. Nu is multi-fabric: two WRITEs to two different fabrics don't conflict, two WRITEs to the same fabric might. So an effect always carries the Ref it acts through:

```
(Ref, effect)
```

The Ref identifies which fabric the effect lands on. Independence and observability are read off this pair, not off the bare effect.

### Why a non-Ref mutation slot contributes nothing

A mutation lands only through a Ref. A mutation slot filled by a non-Ref - *addressless*, e.g. over a Literal - has no Context location to change, only the node's own value. That is a local change, not an effect, so it contributes no tuple. The kind keeps only the observability its yield gives it:

- **Command** (VOID, no yield) -> nothing observable remains -> **INVALID**. It *voids*.
- **Action** (yields) -> the mutate half evaporates, the yield survives -> **degrades to Query**. A ScalarAction degrades to a ScalarQuery, a StreamAction to a StreamQuery.

`Store(Literal([1,2,3]), Literal(4))` voids; `Pop(Literal([1,2,3]))` degrades to a Query yielding `3`. See [observability](../01-foundations/02-mutation.md).

## Examples

```
Store(orders.total, Literal(42))
  mutates {0}, slot 0 <- orders.total (Ref)
  -> tracked effects: { (orders.total, WRITE) }

Copy(src_ref, dst_ref)
  mutates {1}, slot 1 <- dst_ref (Ref)         -> (dst_ref, WRITE)
  slot 0 <- src_ref (Ref, value slot)          -> (src_ref, READ)
  -> tracked effects: { (src_ref, READ), (dst_ref, WRITE) }

Copy(Add(a, Literal(1)), dst_ref)
  mutates {1}, slot 1 <- dst_ref               -> (dst_ref, WRITE)
  slot 0 holds a Query, no Ref                 -> nothing
  -> tracked effects: { (dst_ref, WRITE) }

Add(counter, Literal(1))
  mutates {} (Query), slot 0 <- counter (Ref, value slot)  -> (counter, READ)
  -> tracked effects: { (counter, READ) }

Add(Literal(2), Literal(3))
  no Ref children
  -> tracked effects: {}    # pure
```

## Composition propagation

`composition_effects` = own tracked effects ∪ union of children's `composition_effects`.

```
Store(orders.total, Add(orders.total, Literal(1)))
├── orders.total          [no child Refs, no effects]
└── Add(orders.total, 1)  {(orders.total, READ)}
    ├── orders.total      [no child Refs, no effects]
    └── Literal(1)        {}

own at root:               {(orders.total, WRITE)}
subtree:                   {(orders.total, WRITE),
                            (orders.total, READ)}
```

Effects propagate, they don't migrate: the WRITE belongs to `Store`, not to its parent. The parent's *subtree* set includes it.

## What it buys

- **Observability** - non-return-value subtree is observable iff `composition_effects` contains a WRITE tuple. No WRITE and no return value -> non-observable. (See [observability](../01-foundations/02-mutation.md).)
- **Independence** - two subtrees are independent iff their `composition_effects` share no Ref's fabric. Independent subtrees can be reordered or run in parallel. (Detailed in [01-algebra](01-algebra.md).)
- **Purity** - empty `composition_effects` means the subtree never touches Context. Safe to cache, fold, eliminate.
