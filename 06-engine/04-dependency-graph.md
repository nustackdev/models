# The dependency graph

Attributes depend on attributes. That graph must be acyclic, and unlike the structure, it is not acyclic for free.

## Attributes are relations

Every attribute is a relation: a name mapped to a value over the nodes. A computed attribute's rule produces its value by reading other attributes. "X reads Y" means X depends on Y - Y must be known before X.

## Two kinds of edge, kept apart

- **Structural, same-attribute.** A synthesized attribute folds *the same attribute* up from a node's children; an inherited attribute threads *the same attribute* down from the parent. These edges run along the tree. They are acyclic by construction - the structure itself is ([02-structure.md](02-structure.md)).
- **Cross-attribute.** A rule reads a *different* attribute: `on_loop` reads `has_async_only_atom`. These edges form a graph over attribute *names*. This is the **dependency graph**.

The structural edges are settled by the tree. The dependency graph is not.

## It is a DAG only by enforcement

Nodes are attributes; an edge `X -> Y` means X's rule reads Y. For Nu's attributes:

```
   declared (constants - no outgoing edges)
   mutates            requires_async
        |                   |
        v                   v
 composition_effects   has_async_only_atom
                              |
                              v
                           on_loop
```

A topological order falls right out: declared first, then `composition_effects` and `has_async_only_atom`, then `on_loop`.

But nothing *physically* forbids a cycle. An author could write `has_async_only_atom` reading `on_loop` while `on_loop` reads `has_async_only_atom`:

```
   has_async_only_atom  <-->  on_loop
```

That graph has no valid order. Computing it would need a fixpoint solver - a lattice, iteration to convergence - which the engine deliberately does not have. A cycle here is not slow; it is **unevaluable**.

So the dependency graph is a DAG only if no one wrote a cycle. It is made acyclic by **enforcement**: each computed attribute declares the attributes its rules read; when the language's `Schema` is finalized, the engine builds this graph and topologically sorts it. A cycle makes the sort fail - a clear, build-time error, before any application is ever compiled.

## Three graphs, do not conflate

| Graph                  | Layer | Acyclic because        |
| ---------------------- | ----- | ---------------------- |
| the application        | 2     | construction (a value cannot contain itself) |
| the tree               | 0     | it is the application read as a tree |
| the dependency graph   | 1     | enforcement (topo-sort at schema finalize)   |

The application being acyclic settles only the structural edges. It says nothing about whether the attributes are evaluable. That is a separate guarantee, and the dependency graph is where it is won.

## What it yields

A topological order of attributes. Evaluation walks it: an attribute is computed only after everything it reads. Combined with the structural direction of each flavor - synthesized up, inherited down - this gives finite, ordered passes and no fixpoint solver. That evaluation is [05-compilation.md](05-compilation.md).
