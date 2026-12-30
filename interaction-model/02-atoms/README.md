# 02 - Atoms

The atom kinds made concrete. Each doc deep-dives one atom kind: own mutation, accepted child slots, sub-shapes, examples.

## Docs

0. [00-map.md](00-map.md) - cheatsheet: all atoms and sub-shapes in tables, plus the grand composition matrix.
1. [01-ref.md](01-ref.md) - address atom: dynamic resolution, read / write slot roles.
2. [02-query.md](02-query.md) - value-producing atom: ScalarQuery, StreamQuery, Literal as the trivial Scalar.
3. [03-command.md](03-command.md) - mutating atom: ScalarCommand and the rules around it.
4. [04-action.md](04-action.md) - dual-citizen atom: mutates Context and yields. ScalarAction (`Pop`, `Swap`, `Create`) and StreamAction (`Drain`, `DeleteReturning`).
5. [05-flow.md](05-flow.md) - Command-composing atom: Strategy and Control sub-shapes.
6. [06-span.md](06-span.md) - transparent Interaction sub-kind: Bracket (`Snapshot`, `Transaction`), Policy (`Retry`, `TryCatch`) and Form.
7. [07-form.md](07-form.md) - the Form Span in depth: a typed surface over a yielding body, surface vs node, what lands on a Ref vs a value.
