# Context

What a program can reach is what its [Context](../../interaction-model/README.md) holds. A Cell gets the Context of its caller, and one thing more: which Cell it is.

## Here

**Here** is the Cell a program is running for. The run gives it, the program can't choose it.

```text
Cell             the one named "ideas" beside Here
/team/helper     /team/ideas
/home/helper     /home/ideas
```

Same Spec, same args, same program. Different Here, different Cell.

- it is the Cell, not its place. If the Cell moves, Here is still that Cell.
- a Cell run by another has its own. The innermost counts.
- with it comes the Run, so a program can speak of its own.

## More

Other things can be given the same way: a place to keep data, a screen to draw on. The model names none of them. Whoever runs a Cell decides what it gets.

## What this forces

- **A Spec never names its Cell.** It speaks from Here, and works wherever its Cell is.
- **A Cell can be moved or copied with all it holds.** What the Cells inside say about each other stays true.
- **The System is given too.** A program that isn't given it can't reach it.
