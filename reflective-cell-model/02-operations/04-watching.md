# Watching

To **watch** is to be told when something changes.

## What can be watched

| Watched | Told when |
|---|---|
| a Cell | its name, class or attributes change |
| its Entry | it is placed, moved or detached |
| its children | one comes, goes or gets another place |
| its content | it is set |
| the tops | a Cell becomes one, or is one no more |
| the Cells with one name, class, attribute or Spec | one gets it, or has it no more |
| a Run | it ends |
| its children | it starts another |
| the Runs with no parent, of one Cell or of one Spec | one begins |
| the Runs in one state | one gets into it, or out of it |

The Cells or Runs with one thing are the ones that can be [found](00-walking.md#from-the-whole-forest) by it. What a Step or a Test finds can't be watched: a Test can look anywhere, so every Change anywhere could matter to it.

A watch on a Cell is about the Cell, not about the way that led to it. It goes along when the Cell is renamed, moved or detached. When a Path leads to another Cell later, it doesn't follow.

## Notice

A **Notice** says that something changed, and in which Cell or Run. It is a reason to look again, not a record of what happened.

- several Changes may come as one Notice, and one Change as several.
- a Notice can come late, and in rare cases not at all.
- it never comes before its Change is done. A refused Change gives none.

## What this forces

- **The present decides.** What to do next is read from the System as it is, never from the Notices.
- **Watch, then read.** In this order no Change falls in between.
- **Look now and then without one.** Where a lost Notice would do harm, nothing else finds it.
- **Wider is built from this.** To follow more than one level, watch each Cell on the way.
