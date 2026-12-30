# Reflective cell model

A reflective system, built from cells that can change the cells it is made of.

It needs two things: a tree to hold programs, and a description of each program in it.

## Citizens

- **Cell** - one place in a tree. Has an identity, a name, class and attributes.
- **Spec** - what a Cell is: a versioned function that yields a program.

The **System** is these Cells and the Runs they leave: what ran, and how it ended.

```text
/                          root
├── team
│   ├── ideas              notes 1.2.0
│   └── helper             agent 0.2.0   {source: "../ideas"}
└── status                 chart 2.0.1   {of: "/team/helper"}
```

Cells say where. Specs say what. A program says how, in the interaction model.

## Two forests

Whatever has no parent is a **top**. A top with all inside it is a tree, and all trees together are a **forest**. The System is two of them:

- **Cells** - a parent holds its children. They can be changed.
- **Runs** - a parent started its children. What began is written down and stays.

One top is reserved, the **root**: a Cell that is always there. `/` leads to it, and it can't be moved. Otherwise it is a top like any other.

## Reflection

The System is a Fabric in the Context of the programs it holds.

```text
System  →  holds  →  programs
  ↑                     │
  └──────  change  ─────┘
```

- a program reads the System: it sees which programs there are.
- a program writes the System: it changes which programs there are.
- the program is in the same System it changes.

There is no second language for managing programs, and no outside from which it must be done.

One Cell is not reflective by itself. The System is, because its Cells can reach it.

## Recursion

Everything is a Cell, at every level.

- a Cell holds Cells.
- a Cell runs Cells.
- a Cell changes Cells, itself included.

The operations are the same at every level, so what works for one Cell works for a whole tree of them.

## Layers

- **Structure** - which Cells there are and how they are arranged.
- **Operations** - finding and changing them.
- **Program** - what each one is.
- **Running** - making it happen.

The first three are data. None of them evaluates a program or knows if one is running.
