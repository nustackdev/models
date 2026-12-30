# Spec

A **Spec** is a versioned function from args to a program.

```text
Spec(args)  →  program
```

## Definition

- **id** - its full name.
- **version** - which edition of it.
- **parameters** - the args it takes, by name.
- **body** - yields the program from the args.

## Rules

- a version never changes. A change is a new version.
- same version, same args, same program. Always.

## What this forces

- **A Spec says what a Cell is, not how it is added.** What adds Cells is a program like any other.
- **Specs are outside the System.** A Cell names one, it doesn't contain it.
- **One Spec, many Cells.** Each with its own args.
