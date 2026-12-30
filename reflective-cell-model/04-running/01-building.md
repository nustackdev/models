# Building

**Building** applies a Spec to its args and yields a program.

```text
Spec(args)  →  program
```

It yields the tree and evaluates nothing in it: no Ref is read, no Fabric is touched.

## Rules

- same content, same program.
- content may not build: there is no such Spec, or it doesn't take these args. Then there is no program.

## What this forces

- **Another tree.** Cells form trees, and the program of each Cell is one of its own. Building goes from the first to the second.
- **A built program stays as it is.** New content yields a new program and changes none built before.
