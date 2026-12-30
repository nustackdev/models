# Content

**Content** is what a Cell holds of a Spec.

```text
spec       nuverse.agentic.simple
version    0.2.0
args       {source: "../ideas"}
```

A Cell has one content or none. Without it, it only has a place in the tree.

## Args

Named values for the parameters. A value is whatever the parameter accepts: a number, a Path, a Shape, another program.

- they feed the Spec and can't replace it. The program of a Cell is always its Spec's.
- they are fixed. What changes while a program runs is not args.

## Setting

A sixth [Change](../02-operations/03-changes.md), under the same rules.

**set** gives a Cell a Spec, a version and args. It [builds](../04-running/01-building.md) nothing. Whether content gives a program shows when it is built.

## What this forces

- **What a Cell is can be read.** It is data, like the rest of the Cell.
- **New content, same Cell.** Id, name, class, attributes and children stay.
