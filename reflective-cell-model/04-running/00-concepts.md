# Concepts

- **Program** - an Interaction, as in the [interaction model](../../interaction-model/README.md). A tree of its own.
- **Building** - applying a Spec to args. Yields a program.
- **Running** - building the program of a Cell and evaluating it, for that Cell.
- **Caller** - the program that runs a Cell.
- **Run** - one running of a Cell, as the System remembers it.
- **Here** - the Cell a program is running for.

```text
content   →   program   →   evaluated, for this Cell
        building      running
```

Structure and content are data. This is where something happens.
