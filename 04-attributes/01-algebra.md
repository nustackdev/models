# Algebra

The algebraic properties of Nu kinds: commutativity, associativity, idempotence, determinism, independence, purity. How a kind declares them, how they resolve at an atom, how they hold over a subtree.

## The properties

| Property      | Means                                        |
| ------------- | -------------------------------------------- |
| Commutativity | order of children doesn't matter             |
| Associativity | grouping of same-kind nesting doesn't matter |
| Idempotence   | running twice equals running once            |
| Determinism   | same input → same output                     |
| Independence  | two subtrees touch disjoint Refs' fabrics   |

Each is declared by the kind - `Add` is commutative, `Append` is not idempotent. Undeclared means false; the evaluator doesn't speculate.

## Independence and Parallelism

Two subtrees are **independent** when neither produces an observable change the other consumes - their effects touch disjoint fabrics.
Independence rests on the observability phenomenon from [01-foundations/02-mutation.md](../01-foundations/02-mutation.md).

They are the real basis of parallelism: children that are independent and commutative can be parallellized, so parallelism could be inferred from them.
The model doesn't do that yet - a kind declares `exec_order` directly. That may change later.

## Annotation: per-kind declaration

Each kind declares the properties it holds. Undeclared = false / unknown. The evaluator doesn't speculate.

```python
class Add(Query):
    commutative = True
    associative = True
    deterministic = True

class Parallel(Strategy):
    commutative = True
    associative = True

class Sequential(Strategy):
    associative = True
    commutative = "if-independent"   # holds when children are independent

class Store(Command):
    idempotent = True                # store same value twice = once

class Append(Command):
    idempotent = False

class Now(Query):
    deterministic = False
```

**Conditional commutativity** is its own annotation value (`"if-independent"`). It tells the evaluator: this kind commutes when children are independent, otherwise it doesn't. `Sequential(c1, c2)` is the canonical case. `Add(a, b)` doesn't need this because Add commutes regardless of whether `a` and `b` share Refs.

Independence and purity are not declared; they're derived.

## Atom-level resolution

For a constructed atom:

- **Declared properties** are read off the kind directly: `atom.kind.commutative`, `atom.kind.idempotent`, etc.
- **Conditional commutativity** resolves at the atom: `Sequential` with independent children → commutative; otherwise not.
- **Independence** is a relation between two atoms (or two subtrees), computed from their tracked effect sets.
- **Purity** of an atom: own tracked effects are empty.

## Composition propagation

How each property holds over a whole subtree:

| Property      | Holds over subtree iff                                                 |
| ------------- | ---------------------------------------------------------------------- |
| Commutativity | the root atom's kind is commutative (unconditionally, or conditionally with independent children) |
| Associativity | the root atom's kind is associative (rebracketing same-kind nestings is always safe)     |
| Idempotence   | every atom in the subtree is idempotent **and** the composition shape preserves it       |
| Determinism   | every atom in the subtree is deterministic                                               |
| Independence  | rolled-up tracked effect sets of the two subtrees share no fabric                        |
| Purity        | rolled-up tracked effect set is empty                                                    |

Notes:

- **Associativity** propagates trivially because it's about same-kind nesting, not subtree contents.
- **Commutativity** is local to the atom holding the children; it doesn't propagate downward.
- **Idempotence** at composition is subtle. Composing two idempotent Commands isn't always idempotent in general; safe cases are flagged by the kind (e.g. `Sequential` of identical idempotent Commands collapses).
- **Determinism** breaks at the first non-deterministic atom anywhere in the subtree.
- **Independence** and **Purity** roll up the effect set straight from [02-effects](02-effects.md).

### Worked examples

```
Add(ref_A.fetch(), ref_B.fetch())
  Add commutative + associative + deterministic
  children independent (different fabrics if A, B differ)
  -> commutative, deterministic; pure if both fabrics share nothing -- but READs make it impure
```

```
Sequential(Store(refA, 1), Store(refB, 2))
  Sequential conditional-commutative + associative
  children independent (disjoint Refs)
  -> commutative in this tree; reorderable
```

```
Sequential(Store(ref, 1), Store(ref, 2))
  Sequential conditional-commutative
  children share ref -> not independent
  -> not commutative; order matters
```

```
Add(Literal(2), Literal(3))
  no Ref children
  -> pure, deterministic, commutative
```

## What it buys

- **Reorder** - commutative compositions can swap children.
- **Regroup** - associative compositions can flatten or rebracket.
- **Parallelize** - independent subtrees can run on different runtimes.
- **Deduplicate** - idempotent operations can collapse repetitions.
- **Cache** - pure subtrees can be folded or memoized.

Each of these is realized by a meta-Nu transformation (own doc, pending).
