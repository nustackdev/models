# Phases

All programming-language phases, and which ones Nu owns vs offloads to its host language (Python).

| #   | standard phase                     | what it produces            | who does it for Nu                                                                                                   |
| --- | ---------------------------------- | --------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| 1   | source text                        | a string                    | user writes Python                                                                                                   |
| 2   | lex                                | tokens                      | Python lexer                                                                                                         |
| 3   | parse                              | concrete syntax tree        | Python parser                                                                                                        |
| 4   | AST build                          | abstract syntax tree        | Python evaluates `Add(Literal(1), Literal(2))` and our tree *is* the AST. This is the Nu phase called **Construct**. |
| 5   | desugar                            | core AST                    | n/a - no surface syntax of our own                                                                                   |
| 6   | name resolution                    | bound AST                   | n/a - Refs are first-class data, not lexical                                                                         |
| 7   | macro expansion / rewrite          | rewritten AST               | optional Nu phase - **Rewrite**                                                                                      |
| 8   | semantic analysis / attribute eval | decorated AST               | Nu phase - **Compile** (attribute sweeps)                                                                            |
| 9   | well-formedness / type check       | same + verdicts             | Nu phase - **Validate**                                                                                              |
| 10  | IR lowering                        | intermediate representation | skipped - we interpret the tree                                                                                      |
| 11  | optimization                       | optimized IR                | skipped (Rewrite is the analog)                                                                                      |
| 12  | code generation                    | target code                 | Nu phase - **Compile** (closure emit)                                                                                |
| 13  | linking / loading                  | runnable image              | n/a                                                                                                                  |
| 14  | execution                          | values, effects             | Nu phase - **Evaluate**                                                                                              |

## What this means

Nu is the back half of a normal pipeline: tree-build (host) -> compile -> well-formedness -> interpret. No IR, no linker. The "compile" phase covers both the semantic-analysis step (attribute sweeps over the tree) and the codegen step (closures emitted per node).

Closest theoretical neighbors:
- **Lisp / Scheme** interpreters - the tree *is* the program, evaluated directly. Nu does the same.
- **Attribute grammars** (Knuth) - the attribute-sweep step lives inside Nu's compile phase.
- **Term rewriting systems** with a semantic-analysis pass - Rewrite + Compile together.

## Which phases are Nu's

Five named phases, in order, each with a verb and an artifact:

| # | phase verb | artifact   | notes                                                                |
|---|------------|------------|----------------------------------------------------------------------|
| 1 | construct  | Term       | assemble the tree (host-driven, total, never fails)                  |
| 2 | rewrite    | Term       | optional tree-to-tree transformations                                |
| 3 | compile    | Program    | index + attribute sweeps + closure emit; one phase, three acts       |
| 4 | validate   | Validation | run laws as predicates over the Program; raise on ERROR              |
| 5 | evaluate   | Evaluation | drive the root atom against an initial Context                       |

The first three are pure. Validate raises or passes; it doesn't transform. Evaluate is the only effectful phase.

## What compile does

Three acts, one verb. Inside `compile(term, schema) -> Program`:

1. **index** - walk the Term in preorder, assign each position a dense `nid`, fill the structural columns (`terms`, `children`, `parent_id`, `path_of`, `id_of`).
2. **attribute sweeps** - for each computed attribute in schema's topological order, fill a column by synthesis (bottom-up) or inheritance (top-down).
3. **emit** - reverse-preorder walk; each Term's `compile(nid, children)` / `acompile(nid, children)` produces a thunk that captures its child thunks. The Program's `thunks` / `athunks` columns are the runnable form.

Output is a Program: an indexed Term with attribute and thunk columns. A Runtime drives it. No IR, no optimizer.
