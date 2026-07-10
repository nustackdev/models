# Compilation

How a description becomes a Program. The phase has three acts.

## Three acts, one verb

```
compile(term, schema) -> Program
```

Inside, in order:

- **index** - walk the Term in preorder, assign each position a dense `nid`, fill the structural columns (`terms`, `children`, `parent_id`, `path_of`, `id_of`).
- **attribute sweeps** - for each computed attribute in schema's topological order, fill a column by synthesis (bottom-up) or inheritance (top-down).
- **emit** - reverse-preorder walk; each Term's `compile(nid, children)` and `acompile(nid, children)` produce a thunk (sync and async) that captures its child thunks. The Program's `thunks` / `athunks` columns are the runnable form.

The Program holds the Term by reference - never copied - plus three flat columns: the index, the attribute store ([06-store.md](06-store.md)), and the thunks.

## Around the phase

- **construct** - build a description: a Term DAG ([02-structure.md](02-structure.md)). Total. Computes nothing, checks nothing, never fails. This is layer 2.
- **metaprogram** - processes over a Program: walk, rewrite, gate. See [07-metaprogramming.md](07-metaprogramming.md).

Compile is layer 0. It does not touch the host language and it does not know what any attribute means.

## Directional sweeps

The attribute pass is the middle act. Each computed flavor is evaluated in its own direction:

- **declared** - a schema constant. Read off the class. Nothing to compute.
- **synthesized** - fold child values up. `combine(base(node), [child values])`.
- **inherited** - thread the parent value down. `root` at the root, `derive` below it.

The order has two parts:

- **across attributes** - the topological order of the dependency graph ([04-dependency-graph.md](04-dependency-graph.md)). An attribute is evaluated only after every attribute its rules read.
- **within an attribute** - the structural direction of its flavor: synthesized sweeps leaves-to-root, inherited sweeps root-to-leaves.

Together these are finite, ordered passes. No fixpoint solver, no iteration to convergence.

## Why directional is enough

Every layer-1 analysis is directional. No analysis needs a value to depend on itself. Even name binding is an inherited attribute - the scope environment threads top-down, a Ref reads it where it sits. There are no cross-references and no cycles to chase, so a Datalog-style fixpoint solver is never needed. The dependency DAG plus the structural direction settle the whole evaluation.

## Why emit

Naive interpretation walks the Term tree on every call and dispatches `term.eval(rt, nid)` per node. Compile pre-builds a per-node thunk that captures its child thunks, so the hot recursion runs closure-to-closure with no method lookup. The cost is paid once, at compile time, and reused across every evaluation. The Program is the codegen artifact; the Runtime drives it.
