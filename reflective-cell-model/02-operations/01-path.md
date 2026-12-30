# Path

A **Path** leads to one Cell by names, step by step.

```text
/                   the root
/team/ideas         from the root
draft               my child
../ideas            my sibling
.                   myself
```

## Steps

Joined by `/`:

- a name - the child with this name.
- `..` - the parent.
- `.` - the Cell itself.

A Path that starts with `/` starts at the root, whatever Cell it is used from. Any other starts from that Cell.

```text
path  =  "/" ( step ( "/" step )* )?
      /  step ( "/" step )*

step  =  ".." or "." or a name
```

## Result

One Cell or none. Followed when it is used, so it leads to whatever is there then.

- every step is really taken. `foo/..` leads nowhere if there is no `foo`.
- the root has no parent, so `..` from it leads nowhere. From any other top it does the same.

## Path and id

| | Leads to | After a rename or move |
|---|---|---|
| **Path** | the Cell that is there now | another Cell, or none |
| **id** | this Cell, in whatever tree | the same Cell |

Hold an id when the Cell matters. Hold a Path when where it is matters.

A Path can start from any Cell, so also from one reached by its id, or by a [Step](00-walking.md).

## The path to a Cell

The names from the root down to it. Every Cell under the root has exactly one, since siblings never share a name. One in another tree has none: nothing leads to it from the root.
