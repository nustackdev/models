# Definitions

## Cells

- **Cell** - what the trees are made of. Everything is a Cell, whether it holds others or not.
- **Leaf** - a Cell that holds no others.
- **Top** - a Cell with no parent.
- **Tree** - a top with all its descendants.
- **Forest** - all the trees together.
- **Root** - the top that is always there. A [Path](../02-operations/01-path.md) can start at it, and it is never moved. Its name is the name of the System.

## Relations

- **Parent** - the Cell another Cell sits in.
- **Child** - a Cell directly inside another.
- **Sibling** - a Cell with the same parent.
- **Ancestor** - the parent, its parent, and so on up.
- **Descendant** - a child, its children, and so on down.
- **Subtree** - a Cell with all its descendants.

## Among siblings

- **Name** - what a Cell is called. Siblings never share one.
- **Position** - where a Cell stands among its siblings. Siblings are ordered, tops are not.

## Together

```text
/                          the root, a top
└── team                   a Cell       parent: /      position: 0
    ├── ideas              a Leaf       parent: team   position: 0
    └── helper             a Leaf       parent: team   position: 1

draft                      a top
draft                      a top, not a sibling of the other
```

This is one forest of three trees. Runs form another, in the same words, but for names: see [running](../04-running/02-running.md#run).
