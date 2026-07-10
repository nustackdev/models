# Nu on top

Nu is one layer-1 language built on the engine. Every Nu concern lands as attributes.

## The uniform shape

Each Nu concern has the same shape: **declared data, plus a synthesized or inherited fold, plus a layer-1 walk or gate that consumes it.**

| Nu concern           | Attributes                                                                                            |
| -------------------- | ----------------------------------------------------------------------------------------------------- |
| sorts                | declared `sort` + a subsort map Nu owns                                                               |
| effects              | declared `mutates` + synthesized `composition_effects`; purity derived from it                        |
| cardinality          | declared `cardinality` + synthesized `child_cardinality` (scalar / stream / void / transparent)       |
| sync / async         | declared `requires_async`, `async_affinity` + synthesized `has_async_only_atom` + inherited `on_loop` |
| exec order           | declared `exec_order` (sequential / parallel)                                                         |
| algebra              | declared `commutative`, `associative`, `idempotent`, `deterministic`                                  |
| rewrites, evaluators | meta-tools over the Program, no engine concept                                                 |
| validity, checks     | gates: meta-tools that walk and judge, no engine concept                                              |

A Term kind is a thin bag of declared attributes. Nu adds concern after concern this way, and **the engine never grows**: it stays Term plus Attribute while every new Nu concern is just more attributes in the schema.

## The combination case

Sync/async is the proof that three flavors are enough. `on_loop` is inherited, threaded top-down. But at a parallel node, each child's value also depends on that child's *synthesized* subtree content - whether `has_async_only_atom` holds for that subtree. One `derive` function reads the parent's inherited value and a child's synthesized value in the same step.

Inherited and synthesized meet inside a single rule. No fourth flavor is needed; the engine does not grow a new concept to handle it.

## What this buys

Nu's content stays content. Sorts, effects, cardinality, sync/async - none of them are engine concepts. The engine could carry a calculator or a regex matcher instead of Nu and could not tell the difference. The cut between layer 0 and layer 1 holds: structure below, meaning above.
