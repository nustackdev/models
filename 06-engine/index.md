# 06 - Engine

Layer 0: the structural floor underneath Nu. A domain-free engine of two concepts, Term and Attribute. Nu is content built on top of it.

Foundations to details: the layers, the node, how nodes compose, the value on a node, how values depend on each other, how compilation works, what is stored, what you do with it, how Nu instantiates it, the theory it rests on.

1. [00-layers.md](00-layers.md) - engine / language / application; the three structures; each layer produces one.
2. [01-term.md](01-term.md) - the primitive: kind, children, payload. Pure immutable data, no parent, no position.
3. [02-structure.md](02-structure.md) - Terms composed into a description: a DAG, acyclic by construction; the tree interpretation; path as identity.
4. [03-attribute.md](03-attribute.md) - a named value on a Term class. The three flavors: declared, synthesized, inherited.
5. [04-dependency-graph.md](04-dependency-graph.md) - attributes as relations; the cross-attribute dependency DAG, acyclic by enforcement.
6. [05-compilation.md](05-compilation.md) - the compile phase: index, attribute sweeps, closure emit; finite ordered passes, no fixpoint solver.
7. [06-store.md](06-store.md) - the `attr(path, name, value)` relation: the only thing stored, the memo, point read.
8. [07-metaprogramming.md](07-metaprogramming.md) - processes over a Program: walk, rewrite, gate, validate. None mutate it.
9. [08-nu-on-top.md](08-nu-on-top.md) - Nu as a layer-1 instance: every concern maps to declared + synthesized/inherited attributes.
10. [09-theory.md](09-theory.md) - attribute grammars, decorated AST, EAV, hash-consing; what is specific to Nu.
