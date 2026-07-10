# Kinds

[Observability](02-observability.md) gives two atom-level paths: **mutate** Context, or **yield** a value into a mutating chain. The kinds enumerate the atom roles Nu provides along those paths, plus the composition glue that ties mutating atoms into larger programs.

Nu has six kinds:

| Kind        | Mutates Context | Yields a value      | Role                               |
| ----------- | --------------- | ------------------- | ---------------------------------- |
| **Ref**     | no (own)        | yes (address/value) | address atom; only path to Context |
| **Query**   | no              | yes                 | pure value producer                |
| **Command** | yes             | no                  | pure mutator                       |
| **Action**  | yes             | yes                 | dual citizen; mutates and yields   |
| **Flow**    | no (own)        | no                  | composes mutating children         |
| **Span**    | transparent     | transparent         | cross-cutting wrapper              |

Deep dives per kind live in [../02-atoms/](../02-atoms/index.md). This doc is the high-level breakdown and the composition rules between kinds.

## Ref

A name for a location. The only atom that touches Context. Two roles in one:

- a **symbol** naming an address;
- a **Nu atom** that, in a value slot, yields the value at that address.

Examples: `user_ref`, `config["theme"]`, `counter`, `orders[i]`.

Refs are the seam. Every READ, WRITE in a Nu program happens at a Ref. No Refs in a subtree, no effects in the subtree.

## Query

An atom that yields a value and never mutates Context on its own (its subtree may still mutate via Action descendants). Pure expression-level work: arithmetic, comparison, projection, iteration that produces values.

Examples: `Add(a, b)`, `Eq(x, y)`, `Map(items, f)`, `Literal(5)`.

## Command

An atom that mutates Context and yields nothing. The pure mutator: it writes through one or more Ref children and that is its only output.

Examples: `Store(ref, value)`, `Copy(src, dst)`, `Append(list_ref, item)`, `Delete(ref)`.

## Action

An atom that mutates Context **and** yields a value. The deliberate hybrid: real-world operations that atomically write and return (pop, swap, INSERT...RETURNING, POST /resource → id).

Examples: `Pop(list_ref)`, `Swap(ref, new_value)`, `Take(stream_ref)`, `Create(collection_ref, payload)`.

Action exists because modelling these as Command-then-Query would lose atomicity. One syscall, one transaction, one network roundtrip becomes two unrelated steps.

Like Query, Action splits on cardinality: a **ScalarAction** mutates and yields one value, a **StreamAction** mutates and yields many (`Drain` a queue, `DELETE ... RETURNING` over a predicate). The atom deep dive is in [../02-atoms/04-action.md](../02-atoms/04-action.md).

## Flow

An atom that composes mutating children into a larger mutation-shaped program. Yields nothing. Mutates nothing on its own. Its body slot doesn't need a value; it needs a *mutator* (Command, Action, or another Flow whose own leaves are mutators).

Examples: `Sequential(c1, c2, ...)`, `IfDo(cond, body)`, `ForEachDo(items, body)`, `Parallel(c1, c2)`.

Flow's child should contain mutating atom, otherwise it is meaningless (yields nothing, no mutation downstream -> no observability).

## Span

A transparent wrapper for cross-cutting concerns: snapshotting, transactions, retry, fallback. It wraps any Nu and forwards the body's yield in the same shape and protocol. The Span atom is always a Span; parents slot-fit it by looking through to the body's yield, not by re-typing.

Examples: `Snapshot(body)`, `Transaction(body)`, `Retry(body, policy)`, `TryCatch(body, handler)`.

Span doesn't change the composition matrix below: it inherits its body's slot fit.

## Composition matrix

Rows are parents, columns are children. Cells: ✓ accepted, ✗ rejected.

| parent      | Ref | Query | Command | Action | Flow |
| ----------- | --- | ----- | ------- | ------ | ---- |
| **Ref**     | ✓   | ✓     | ✗       | ✓      | ✗    |
| **Query**   | ✓   | ✓     | ✗       | ✓      | ✗    |
| **Command** | ✓   | ✓     | ✗       | ✓      | ✗    |
| **Action**  | ✓   | ✓     | ✗       | ✓      | ✗    |
| **Flow**    | (p) | (p)   | ✓       | ✓      | ✓    |

`(p)` = accepted only as a parameter slot (`cond`, `items`, `count`), never as a body peer.

### One rule decides every cell

The cells are applications of [observability](02-observability.md). Examples:

- A yielding parent (Q / A) must ride a mutating ancestor chain - so its slots feed that chain, and a child that doesn't yield has nothing to feed.
- A non-yielding parent (Flow) draws its observability from the subtree - so its body slot must hold a mutator.
