# Cardinality

How scalar and stream Nus compose across a parent-child edge. The laws that govern when composition is direct, lifted, pulled, or refused.

## Two cardinalities

Each value-producing Nu yields in one of two shapes:

- **SCALAR** - one value.
- **STREAM** - 0..N values.

A Query is one or the other (ScalarQuery vs StreamQuery). Commands and Flows yield nothing - that is `VOID` - so the scalar/stream split doesn't apply to them. Actions mirror Query: a ScalarAction yields one value (`SCALAR`), a StreamAction yields N (`STREAM`). Refs yield one value, so they're `SCALAR`. A Span forwards whatever its body yields - it is `TRANSPARENT` - so the yield-shape at a Span edge matches the body's.

The declared attribute is `cardinality`. Every kind fixes its own: `ScalarQuery` is `SCALAR`, `StreamQuery` is `STREAM`, `Command` is `VOID`, `ScalarAction` is `SCALAR`, `StreamAction` is `STREAM`, `Span` is `TRANSPARENT`. The one synthesized attribute is `child_cardinality` - the cardinality of the node's child. A `TRANSPARENT` kind reads it to know what it actually resolves to, and the scalar-stream law reads it to catch a scalar consumer fed a stream - and that same law gates a StreamAction the way it gates a StreamQuery, off cardinality alone, with no per-kind special case.

## API

Each cardinality exposes one operation, with a sync/async twin:

| Cardinality | Sync   | Async   |
| ----------- | ------ | ------- |
| SCALAR      | `eval` | `aeval` |
| STREAM      | `open` | `aopen` |

`eval` / `aeval` return one value. `open` / `aopen` return a (async) generator yielding 0..N values, closed when drained.

## Composition matrix

A consumer asks a producer for values. The matrix says what happens at the edge.

```
              producer
              SCALAR       STREAM
consumer
SCALAR        direct       REFUSED
STREAM        lifted       pulled
```

- **SCALAR / SCALAR - direct.** Consumer asks, producer answers. One call, one value.
- **STREAM / STREAM - pulled.** Consumer pulls, producer yields. Iterator stacking lives here.
- **STREAM / SCALAR - lifted.** A scalar producer answers a stream question by yielding its value once. Free derivation.
- **SCALAR / STREAM - REFUSED.** See below.

## REFUSED forces explicit reduction

A stream producer can't honestly answer a scalar question - there's no canonical reduction. First? Last? Sum? Collect? The choice belongs to the consumer.

So the consumer names it: `First`, `Last`, `Collect`, `Reduce(op, init)`. Each is a ScalarQuery whose child is a StreamQuery. Once named, the edge becomes SCALAR / SCALAR, direct - the reduction Nu pulls from the stream child internally.

This is what bridges row 4. The choice lives in the tree, not in implicit defaults.

## Cardinality propagation

A Nu's `cardinality` is fixed by its root atom's kind. Each kind has a fixed rule:

| Kind                              | `cardinality`             |
| --------------------------------- | ------------------------- |
| Ref, Literal, ScalarQuery         | SCALAR                    |
| StreamQuery                       | STREAM                    |
| Reduction (First, Collect, ...)   | SCALAR (with stream child)|
| ScalarAction                      | SCALAR                    |
| StreamAction                      | STREAM                    |
| Command, Flow                     | VOID                      |
| Span                              | TRANSPARENT               |

Span is the only kind whose effective yield is read from below at the edge: it declares `TRANSPARENT` and its `child_cardinality` says what it actually resolves to. Every other kind fixes its yield by class. The Span atom remains a Span; only the yield is forwarded.

## Choosing an atom's cardinality

An atom does not decide scalar-vs-stream per call - its kind fixes it. Pick the kind and the cardinality follows:

- yields one value -> `ScalarQuery` / `ScalarAction` / `Ref` (SCALAR)
- yields many -> `StreamQuery` / `StreamAction` (STREAM)
- folds many to one -> `Reduction` (SCALAR, requires a stream child)
- stream in, stream out -> a lens (`Map`, `Filter`): a StreamQuery pulling a stream child
- yields nothing -> `Command` / `Flow` (VOID)
- forwards its body's shape -> `Span` (TRANSPARENT)

So almost every atom is mono-cardinality and never branches on shape. The one polymorphic case is the Span: it forwards whatever its body yields, so a transparent atom is the only kind whose single implementation handles both scalar and stream - it reads `child_cardinality` and drives the body accordingly.

## Common structures

Patterns that fall out of the matrix. Naming for orientation; nothing here is a separate primitive.

### Iterator

A StreamQuery that yields values from a source. `ItemsOf(coll_ref)`, `KeysOf(dict_ref)`. Pulled lazily - no materialization until the consumer asks.

### Iterator stacking

Chained STREAM / STREAM edges. `Filter(Map(ItemsOf(ref), x+1), x>0)` - three pulled-cell edges in a row. Values flow per-pull, no intermediate buffers.

Imperative parallel - each stage is `xs ← T(xs)`, composed:

```python
xs = list(coll)
xs = [t1(x) for x in xs]      # stage 1: Map(_, t1)
xs = [t2(x) for x in xs]      # stage 2: Map(_, t2)
xs = [x for x in xs if p(x)]  # stage 3: Filter(_, p)
```

Each stage rebinds `xs`. The pipeline is the composition `(filter p) ∘ (map t2) ∘ (map t1)` over the source. Iterator stacking is the same composition applied lazily - values traverse all stages per-pull, no intermediate list.

### Reduction

A ScalarQuery that consumes a stream child to produce one value. `First`, `Last`, `Collect`, `Reduce(op, init)`. Bridges the REFUSED cell explicitly.

Imperative parallel: `next(iter(coll))`, `list(coll)`, `functools.reduce(op, coll, init)` - explicit reducer over an iterable.

### Bracket (context manager)

A Bracket Span around a body - `Snapshot`, `Transaction`. The bracket persists across whatever the body yields (one value, a stream of values, a Flow's commands). The canonical scope-bound producer.

Imperative parallel: `with snapshot(): ...` / `with transaction(): ...` - the `with` block holds the resource open across whatever the body does.
