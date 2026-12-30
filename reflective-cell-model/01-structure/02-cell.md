# Cell

A **Cell** has an identity. It stays the same Cell whatever else about it changes.

## Properties

|                | What                    | Changes |
| -------------- | ----------------------- | ------- |
| **id**         | which Cell it is        | never   |
| **name**       | what it is called       | yes     |
| **class**      | tags: any number        | yes     |
| **attributes** | names with values       | yes     |

```text
id            h1
name          helper
class         web service
attributes    {icon: "bot", owner: "ann"}
```

Where a Cell is belongs to its Entry ([tree](01-tree.md)).

## Slugs

Ids, names, classes and the names of attributes are **slugs**: letters, digits, `-` and `_`. Nothing else.

So every other sign is free to mean something in a [Path](../02-operations/01-path.md), and a slug never has to be escaped.

Only the value of an attribute is free: `{title: "Notes v1.2"}`. It is a text, a number, true or false.

## Identity

- given once, when the Cell is made.
- never changed, never reused.
- survives a rename, a move and being detached.

Whatever is kept about a Cell anywhere is kept by its id.

## Name

What a Cell is called, by people and in paths.

- it stays with the Cell, wherever that is. A top may have none.
- siblings never share one ([tree](01-tree.md)). It is the only property with a rule about other Cells.
- it can change, so it never identifies a Cell. The id does.

## Class and attributes

They mark a Cell, so it can be found and treated by what it is.

- **No meaning of their own.** Structure only keeps them. What `web` means is up to whoever looks for it.
- **They belong to the Cell.** Two Cells alike in everything else can be marked differently.
- **Some names are taken.** No attribute is called id, name or class.
