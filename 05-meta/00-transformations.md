# Meta-Nu transformations

Rewrites that map a Nu to an equivalent Nu. Used by the evaluator and by analysis tools.

## Common rewrites

| Rewrite                      | Example                                    |
| ---------------------------- | ------------------------------------------ |
| Constant folding             | `Add(2, 3)` → `Literal(5)`                 |
| Common-subexpression         | shared `ref.fetch()` collapsed to one read |
| Independence parallelization | `a >> b` where independent → `a \| b`      |
| Sentinel short-circuit       | `Add(EMPTY, x)` → `INVALID`                |
| Identity elimination         | `Add(x, 0)` → `x`                          |

## Equivalence

Two Nus are **equivalent** if they have the same effect on the Context for any starting Context. Rewrites must preserve equivalence.

## When transformations apply

- At construction time (constant folding from literals).
- At analysis time (independence checking, planning).

## Why this is meta-Nu

Transformations operate on Nu trees, producing Nu trees. They don't run Nus; they reshape them. Composition rules bound which reshapes are valid.
