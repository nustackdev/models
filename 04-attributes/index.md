# 04 - Attributes

Nu runs on the attribute engine. Every Nu concern - structure, effects, cardinality, sync/async, composition order, algebra - becomes an attribute on a Term. The engine sorts the attributes by dependency, evaluates them over a tree, and the rules read the results.

Start with the attribute set, then read the four concern docs.

0. [00-attributes.md](00-attributes.md) - the full attribute set: every attribute, its flavor (declared / synthesized / inherited), and the value types. Read this first.
1. [01-algebra.md](01-algebra.md) - the algebra concern: `commutative`, `associative`, `idempotent`, `deterministic`. Independence and purity stay derived.
2. [02-effects.md](02-effects.md) - effects. `mutates` declared (mutation intent), `composition_effects` synthesized, the `Effect` members READ / WRITE, why mutation is not an effect, propagation.
3. [03-eval-modes.md](03-eval-modes.md) - sync/async. The declared bools `requires_async` and `async_affinity`, the synthesized folds `has_async_only_atom` / `has_sync_only_atom`, the inherited `on_loop`, hybrid parallel as a first-class shape.
4. [04-cardinality.md](04-cardinality.md) - cardinality. SCALAR / STREAM / VOID / TRANSPARENT, the 2x2 composition matrix (direct / lifted / pulled / REFUSED), `child_cardinality`, Span transparency.
5. [05-exec-order.md](05-exec-order.md) - exec order. The declared `exec_order`: SEQUENTIAL or PARALLEL, and why it is not inferred yet.

Sentinels (EMPTY / INVALID) and their propagation rule live in [../07-runtime/03-sentinels.md](../07-runtime/03-sentinels.md).
