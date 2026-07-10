# Exec order

`exec_order` is a declared attribute on Flow kinds. It says whether a Flow runs its children one after another, or at the same time.

| Value        | Means                                                        |
| ------------ | ------------------------------------------------------------ |
| `SEQUENTIAL` | children run in order, each finishing before the next starts |
| `PARALLEL`   | children run at the same time                                |

A Flow kind fixes its own: `Sequential` is `SEQUENTIAL`, `Parallel` is `PARALLEL`.

## Why declared, not inferred

`exec_order` could in principle be inferred - children that are independent and commutative can run in parallel safely (see [01-algebra.md](01-algebra.md)). The model doesn't do that yet. Inferring order needs a formal treatment first, so for now a kind declares `exec_order` directly and the author's choice stands. That may change later.
