# Walking

A **Step** goes from one Cell to others, along its tree.

Runs form trees too, so all of this holds for them as well: every Step, its order, and the questions about two.

## To one

| Step | Leads to |
| --- | --- |
| **parent** | the Cell it sits in |
| **first child**, **last child** | the first and the last directly inside it |
| **next**, **previous** | the sibling right after it, right before it |
| **top** | the end of the way up: the one with no parent. Maybe itself |

## To many

| Step | Yields | Order |
| --- | --- | --- |
| **children** | the Cells directly inside it | by position |
| **descendants** | children, their children, all the way down | tree order |
| **siblings** | the other children of its parent | by position |
| **all next** | the siblings after it | by position |
| **all previous** | the siblings before it | nearest first |
| **ancestors** | parent, its parent, up to the top | nearest first |

## Order

Cells come in the order they are found. Down, that is **tree order**: a Cell before its descendants, siblings by position.

```text
/                 1
├── team          2
│   ├── ideas     3
│   └── helper    4
└── status        5
```

Up and backwards, the nearest is first.

## From many

A Step from many Cells goes from each in turn. It yields what all of them found, no Cell twice, in the order found.

```text
ideas, helper, status    parent    →    team, /
```

So Steps can follow each other, whether one Cell comes out or many.

## From the whole forest

Some start from no Cell at all. They look in every tree.

| Yields | In order |
| --- | --- |
| all **tops** | none for Cells. Runs as they began |
| the Cells with one **name**, one **class**, one **attribute** or one **Spec** | none |
| the Runs of one **Cell**, or of one **Spec** | as they began |
| the Runs in one **state** | as they got into it |

An attribute is asked for by its name, whatever the value.

Steps go on from there, each in the tree it is in.

## Questions

- **contains** - is the other inside it, or is it the same Cell?
- **before** - does it come first in tree order? A Cell is before what is inside it.
- **is top** - has it no parent?

Two Cells with no tree in common are not before each other, and neither contains the other.

## What this forces

- **Empty is an answer.** A top has no parent and no siblings, a Leaf has no children. None of this is an error.
- **Steps never leave the tree they start in.** From one top none leads to another.
- **Two are enough.** Parent, and children in their order, are the only basic Steps. The rest are made of them.
