# Structure

How Terms compose into an application, and how the engine identifies a node.

## A description is a DAG

A Term's children are Terms. A **description** is a Term together with all its descendants - a whole application (structure 1).

It is a **DAG**, not a tree. Terms are immutable values with no position, so the same Term can sit in more than one slot. A description that reuses a value shares substructure:

```
        Store
       /     \
   counter    Add
       \     /   \
      counter   Literal(1)
```

`counter` is one Term, held by both `Store` and `Add`. The object graph shares it.

**Acyclic by construction.** A Term is built before anything can hold it, so no Term can contain itself, directly or transitively. Sharing with no cycles is exactly a directed acyclic graph. Nothing has to enforce this; it falls out of immutable bottom-up construction.

## The tree interpretation

The compile phase reads the description as a **tree**. A node's identity is its **path** from the root:

```
()      the root
(1,)    the root's second child
(1, 0)  that child's first child
```

One coordinate, everywhere.

A shared Term reached by two paths is **two nodes**. In the description above:

```
()      Store
(0,)    counter      <-- same Term
(1,)    Add
(1, 0)  counter      <-- same Term, distinct node
(1, 1)  Literal(1)
```

The sharing in the DAG is a memory fact about structure 1. The path view fully un-shares it: each occurrence is its own node with its own identity, and the decoration computed for it ([06-store.md](06-store.md)) is keyed by path, so the two `counter` nodes decorate independently.

## Why path is identity

Identity has to be the path because top-down attributes need it. An [inherited](03-attribute.md) attribute is a value derived from where a node sits relative to the root - it is only evaluable if a node *has* a position. A bare Term has none; the path supplies it. The path is both the address and the position.

## Access

Structure is read straight off the held description, never copied:

- **`term(path)`** - resolve a path by walking `children` from the root.
- **`walk()`** - enumerate every path, root first.
- **`parent`, `children`** - a path's neighbours, by slicing the path.
