# Finding

To **find** is to say which Cells are meant, by what they have and where they are. It takes three things, and no language of its own.

| | Says | Yields |
| --- | --- | --- |
| a [Step](00-walking.md) | where to look | the Cells around one, or around many |
| a **lookup** | one thing they have | those that have it, [in the whole forest](00-walking.md#from-the-whole-forest) |
| a **Test** | whether one is meant | those of the Cells found so far that pass |

## Test

A **Test** is a function from a Cell to yes or no.

```text
/
├── team          class: board
│   ├── ideas     class: web
│   └── helper    class: web    icon: bot
└── status        class: web

from     Step            Test                          yields
/        descendants     has class web                 ideas, helper, status
team     children        has attribute icon            helper
helper   ancestors       has class board               team
/        descendants     has class web, and the        ideas
                         next one has attribute icon
```

- **keep** yields the Cells that pass, **leave out** the ones that don't. Both in the order they came.
- it is an Interaction like any other. So it can take Steps of its own, and Tests are joined by and, or, not.
- it only reads.

## By class and attribute

Most Tests ask for a class or an attribute, so these have a name of their own:

| | Yields |
| --- | --- |
| descendants, children, ancestors **by class** | those with all the classes given |
| descendants, children, ancestors **by attribute** | those with the attribute, or with this value of it |

They add nothing. Each is a Step and a Test.

## Which one

- **Path** - where a Cell is. One Cell.
- **Step and Test** - from a Cell, what is around it. Many Cells, in the order of the Step.
- **lookup** - from nowhere, what has one thing. Many Cells, in any tree.

## What this forces

- **The start says where to look, the Test what is meant.** What a Test says of a Cell is the same from wherever it was found.
- **Whatever can be read can be asked.** What a Cell has, where it is, what it holds, how its last Run ended.
- **Empty is an answer.** Nothing passes, nothing is found. That is no error.
- **Asked when it is used.** A Cell that changes later is not looked at again.
