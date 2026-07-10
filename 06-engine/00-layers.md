# Layers

Three layers, three structures. Where the engine sits, and what each layer contributes.

## The three layers

| Layer | Name        | What it is                                                            |
| ----- | ----------- | --------------------------------------------------------------------- |
| 0     | engine      | domain-free building blocks: Term, Attribute, Schema, the compiler    |
| 1     | language    | a language defined on the engine. Nu is one. Kinds, attributes, gates |
| 2     | application | a program in that language. A Nu app                                  |

- **Layer 0, the engine.** The `Term` and `Attribute` primitives, the `Schema`, the compiler (`compile(term, schema) -> Program`), the generic tools (`walk`, `gate`). Domain-free: it knows no sorts, no effects, no execution. It could carry a calculator, a regex matcher, or Nu, and could not tell which.
- **Layer 1, the language.** Uses the layer-0 primitives to define a real language: the Term kinds, the Attributes, the gates, the high-level tools. Nu is one layer-1 language. This is where "what an effect is" lives.
- **Layer 2, the application.** A program written in the layer-1 language. A Nu app. Built only from layer-1 vocabulary; never touches the engine directly.

## The three structures

Each layer produces exactly one structure.

| Structure | Produced by | What it is                                                 |
| --------- | ----------- | ---------------------------------------------------------- |
| 1         | layer 2     | the application: a DAG of Terms                            |
| 2         | layer 1     | the language laws: a Schema, cored on the dependency DAG   |
| 3         | layer 0     | the Program: index, `attr` relation, thunks                |

- **Structure 1, the application.** Terms composed into a description. A DAG, because immutable Terms can be shared across slots. See [02-structure.md](02-structure.md).
- **Structure 2, the laws.** The `Schema`: the Term kinds and Attributes a language defines. Its core is the attribute-dependency DAG. See [04-dependency-graph.md](04-dependency-graph.md).
- **Structure 3, the Program.** What the compile phase emits: a flat index over the held Term, plus the `attr` relation, plus per-node thunks. See [05-compilation.md](05-compilation.md) and [06-store.md](06-store.md).

## Compilation is the meeting point

Compiling is layer 0 receiving structure 1 and structure 2 and emitting structure 3:

```
compile(application, schema) -> Program
        \_________/  \____/     \_____/
        structure 1  structure 2  structure 3
```

The language builds its `Schema` once, at definition time, and never mutates it again. The engine itself holds no global state: the schema is handed in. The application is the only thing a layer-2 user constructs and hands over.

## Why layered

Building Nu directly entangled the universal primitive (a tree node, walks, registries) with Nu's own content (kinds, effects, cardinality). The cut fixes that. Layer 0 owns structure, layer 1 owns meaning, layer 2 owns a concrete program. Nu users see only Nu; we see the layers when we build Nu.
