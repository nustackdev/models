# Atom map

Cheatsheet for the atom kinds. Tables only.

## Top-level kinds

| Kind         | Purpose                                                  | Examples                                  |
| ------------ | -------------------------------------------------------- | ----------------------------------------- |
| Ref          | address atom                                             | `user_ref`, `config["theme"]`             |
| Interaction  | the work (Query / Command / Action / Flow / Span)        | `Add`, `Store`, `Pop`, `ForEachDo`, `Retry` |

## Interaction sub-kinds

Mutation is attributed via Ref-child slot annotations on parent atoms. "Contributes" = what an atom of this kind contributes through its own slots; subtree set unions contributions across descendants.

| Kind    | Contributes        | Yields           | Children                                          |
| ------- | ------------------ | ---------------- | ------------------------------------------------- |
| Query   | any                | one or N values  | Queries only (may include Actions)                |
| Command | at least one WRITE | nothing          | Queries only (may include Actions)                |
| Action  | at least one WRITE | one or N values  | Queries only (may include Actions)                |
| Flow    | none               | nothing          | ≥1 mutating atom (Command or Action) + Q params   |
| Span    | forwards body's    | forwards body's  | one body (any Nu) + auxiliary Queries             |

Span is **transparent**: it wraps any Nu - Ref, Query, Command, Flow, or another Span - and yields what its body yields in the same shape and protocol. A Form is the one Span that takes values only. The Span atom is always a Span; parents slot-fit it by looking through to the body's yield, not by re-typing.

## Query sub-shapes

| Sub-shape   | Yields    | Examples                                                      |
| ----------- | --------- | ------------------------------------------------------------- |
| ScalarQuery | one value | `Literal(5)`, `Add`, `Eq`, `ref.fetch()`, `Collect`, `First`  |
| StreamQuery | N values  | `Map`, `Filter`, `Take`, `ItemsOf`, `KeysOf`, `ForEach`       |

## Command sub-shapes

| Sub-shape     | Yields  | Examples                          |
| ------------- | ------- | --------------------------------- |
| ScalarCommand | nothing | `Store`, `Copy`, `Append`, `Delete` |

(No StreamCommand: Commands yield nothing, so the scalar/stream split doesn't apply.)

## Action sub-shapes

| Sub-shape    | Yields    | Examples                              |
| ------------ | --------- | ------------------------------------- |
| ScalarAction | one value | `Pop`, `Swap`, `Take`, `Create`       |
| StreamAction | N values  | `Drain`, `DeleteReturning`, `Consume` |

(Action mirrors Query's scalar/stream split: a single atomic mutate-and-yield, one value or many. A scalar consumer of a StreamAction must reduce it, same as a StreamQuery.)

## Flow sub-shapes

| Sub-shape | Children                                | Examples                                              |
| --------- | --------------------------------------- | ----------------------------------------------------- |
| Strategy  | mutating atoms (Command or Action) only | `Sequential` (`>>`), `Parallel` (`\|`), `Race`, `Gather` |
| Control   | mutating atoms + Query params           | `IfDo`, `ForEachDo`, `WhileDo`                        |

## Span sub-shapes

| Sub-shape | Governs    | Mechanism                            | Examples                  |
| --------- | ---------- | ------------------------------------ | ------------------------- |
| Bracket   | lifecycle  | `before` / `after` / `after_failure` | `Snapshot`, `Transaction` |
| Policy    | execution  | re-run / fall back on failure        | `Retry`, `TryCatch`       |
| Form      | surface    | methods, a passthrough               | `Str`, `List`, `Iterator` |

## Effects

| Effect  | Meaning                            | Observable? |
| ------- | ---------------------------------- | ----------- |
| READ    | materialize value from Context     | no          |
| WRITE   | transform the Context              | **yes**     |

(Atoms with no effects are **pure**.)

## Ref slot roles

| Role  | What the parent does           | Effect          | Example position |
| ----- | ------------------------------ | --------------- | ---------------- |
| read  | reads the value at the address | `(ref, READ)`   | operand          |
| write | writes a value to the address  | `(ref, WRITE)`  | mutation slot    |

## Composition matrix

Rows are parents, columns are children. Cells: ✓ accepted, ✗ rejected.

|          | Ref | ScalarQ | StreamQ | ScalarC | ScalarA | StreamA | Strategy | Control | Bracket | Policy | Form |
| -------- | --- | ------- | ------- | ------- | ------- | ------- | -------- | ------- | ------- | ------ | ---- |
| Ref      | ✓   | ✓       | ✓       | ✗       | ✓       | ✓       | ✗        | ✗       | ✓       | ✓      | ✓    |
| ScalarQ  | ✓   | ✓       | ✓       | ✗       | ✓       | ✓       | ✗        | ✗       | ✓       | ✓      | ✓    |
| StreamQ  | ✓   | ✓       | ✓       | ✗       | ✓       | ✓       | ✗        | ✗       | ✓       | ✓      | ✓    |
| ScalarC  | ✓   | ✓       | ✓       | ✗       | ✓       | ✓       | ✗        | ✗       | ✓       | ✓      | ✓    |
| ScalarA  | ✓   | ✓       | ✓       | ✗       | ✓       | ✓       | ✗        | ✗       | ✓       | ✓      | ✓    |
| StreamA  | ✓   | ✓       | ✓       | ✗       | ✓       | ✓       | ✗        | ✗       | ✓       | ✓      | ✓    |
| Strategy | ✗   | ✗       | ✗       | ✓       | ✓       | ✓       | ✓        | ✓       | ✓       | ✓      | ✓    |
| Control  | ✓   | ✓       | ✓       | ✓       | ✓       | ✓       | ✓        | ✓       | ✓       | ✓      | ✓    |
| Bracket  | ✓   | ✓       | ✓       | ✓       | ✓       | ✓       | ✓        | ✓       | ✓       | ✓      | ✓    |
| Policy   | ✓   | ✓       | ✓       | ✓       | ✓       | ✓       | ✓        | ✓       | ✓       | ✓      | ✓    |
| Form     | ✓   | ✓       | ✓       | ✗       | ✓       | ✓       | ✗        | ✗       | ✓       | ✓      | ✓    |

Form sits in both the value and the work columns like Bracket and Policy: a parent looks through it to the body. Its own row is values only, so a Form over a Command or Flow is rejected.
