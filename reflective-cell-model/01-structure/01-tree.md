# Trees

The forest of Cells is made of two sets: **Cells** and **Entries**.

- **Cell** - its id, name, class and attributes. Says nothing about where it is.
- **Entry** - puts one Cell under a parent, at a position.

```text
Cells                    Entries
id      name             cell      parent    position
root    home
t1      team             t1        root      0
i1      ideas            i1        t1        0
h1      helper           h1        t1        1
d1      old
d2      draft            d2        d1        0
```

```text
/                          root, a top
└── team                   t1
    ├── ideas              i1
    └── helper             h1

old                        d1, a top: it has no Entry
└── draft                  d2
```

## Rules

- a Cell has at most one Entry.
- the root is always there and never has one.
- a Cell with an Entry has a name, and siblings never share one.
- a Cell is never its own ancestor.

## What this forces

- **One parent, many children.**
- **Always a forest.** Every Cell is in exactly one tree, whatever was changed.
- **No Entry, a top.** A Cell without one has no parent, so it is the top of a tree. Nothing else has to say so.
- **All trees are alike.** What can be done in one can be done in any. The root is reserved, not of another kind.

## Changes

Where a Cell is changes with its one Entry, and the Cell is not touched. A rename is the reverse: it changes the Cell and no Entry.

| Change | Entry |
|---|---|
| place a top | added |
| move, reorder | edited |
| detach | removed |

- moving a Cell moves its subtree. Nothing below it changes.
- a new Cell has no Entry yet, so it is a top. It can be prepared first and placed when it is done.
- a detached Cell lost its Entry and nothing else, so it is a top. It keeps its name and all inside it. Placing it again brings back the whole subtree.
- placing, moving and renaming are refused if a sibling has the name. Tops are no siblings.
