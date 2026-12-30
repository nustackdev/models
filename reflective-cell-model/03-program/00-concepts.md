# Concepts

- **Program** - an Interaction, as in the [interaction model](../../interaction-model/README.md). A tree of its own.
- **Spec** - a versioned function from args to a program.
- **Args** - named values given to a Spec.
- **Content** - what a Cell holds: which Spec, which version and what args.

```text
Spec  +  args   →  a program
Cell  holds        spec, version, args
```

One Spec, many Cells, each with its own args.
