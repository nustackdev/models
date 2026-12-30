# Running

To **run** a Cell is to build its program and evaluate it, for that Cell.

```text
run(cell)  =  content  →  building  →  evaluating
```

It is an Interaction. So what runs a Cell is a program: the one of another Cell, or the one that opened the System.

## Rules

- a run builds when it begins. New content reaches the next run, not this one.
- a run is a part of its caller. It is over before the caller is.
- a run ends when its program does, when that fails, or when the caller ends it.
- a Cell without a program can't be run. To the caller that is a failure like any other.

## Run

Every run leaves a **Run** in the System: which Cell, the content it was built from, the Run that started it, and how it ended.

```text
/report            ok
├── /report/fetch  ok
├── /report/fetch  ok
└── /report/send   failed
```

- it is there from the moment the run begins, before anything is built.
- it is **going** until it ends. It ends once: well, failed, or cancelled by its caller. That is its **state**.
- one started by the program of another is its child, and stays that. One started from outside any Cell has no parent, so it is a top.
- it has no name and never moves, so there is no Path to it and no Change of its place.
- it says what happened. Changing it starts nothing and stops nothing.

## What this forces

- **One way to run.** Whoever runs a Cell, runs it like this.
- **Runs form a forest too.** The same words hold and the same [Steps](../02-operations/00-walking.md). It says who started what, and needn't have the shape of the Cells.
- **A Cell is not its Runs.** It can run never, once, or many times at once, and is the same Cell.
- **A Run outlives what it is about.** The Cell can change or move, and the Run still says what ran.
- **A Run without an end may still be going, or not.** What ran it can be gone, and the System can't tell.
- **Keeping something running is a program.** So is doing it again, or when something changes.
