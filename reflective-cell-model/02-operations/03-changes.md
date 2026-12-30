# Changes

A **Change** edits Cells and Entries. There are five, and a sixth for [content](../03-program/02-content.md).

| Change | Does | Refused if |
| --- | --- | --- |
| **make** | a new Cell, a top | |
| **copy** | a new Cell with what another one has and holds, a top. With all inside it, if asked | |
| **place** | puts Cells at a place in the tree | one is the root, has no name or has the place inside it, or two siblings would share a name |
| **detach** | takes a Cell out of its parent, with all inside it. It is a top then | it is the root |
| **edit** | sets name, class or attributes | a sibling has the new name, or it has a parent and would have no name |

- the id is never edited. A copy has ids of its own, and none of the [Runs](../04-running/02-running.md).
- what is so already is no error. Detaching a top does nothing.

## Places

- inside a Cell, as the first or the last children.
- next to a Cell, right before it or right after it. It must have a parent.

Placing a Cell that has a parent moves it, with all inside it. Bringing in a top, moving and reordering are all this.

Many go in side by side, in the order given:

- one given twice counts where it was given last.
- when one is inside another, both end up at the place, beside each other.
- a place may be next to one of the Cells themselves. It is then where that one was.

Two Changes come from place and detach:

- **replace** - Cells take the place of another one, or of all children of a parent. The ones that were there are detached, unless they are among the new.
- **wrap** and **unwrap** - one Cell goes around many, or goes away from around them. Its children then stand where it was.

## Rules

- **All or nothing.** A Change happens completely or not at all.
- **Checked where it happens.** What is checked still holds when the Change is made. Nothing comes in between.
- **Names are checked on how it ends.** A Cell can replace one with the same name.
- **Always valid trees.** Before and after every Change the [rules of the trees](../01-structure/01-tree.md) hold.
- **Never silent.** A refused Change changes nothing and says why.

## Together

Several Changes can be made as one, under the same rules. Each of them is still checked as it is made.

```text
make  +  edit  +  place        add a Cell
```

Nobody ever sees it half done.

## Many Cells

A Change can be of every Cell that is [found](02-finding.md).

```text
from             found                       change
/                descendants, if draft       detach
/team            children                    edit      class: + archived
/team/inbox      children, if done           place     last in /team/archive
```

- the Cells are found first, then changed. What it changes never alters what it found.
- it is one Change: if one Cell is refused, none is changed.
- of no Cells, it changes nothing. That is no error.
