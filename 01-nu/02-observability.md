# Observability

An interaction matters only if it is **observable**. Anything else is wasted compute.

## Definition

Observability applies at both atom and composition levels.

An **atom** is observable in its place iff:

- it mutates Context (own WRITE), **or**
- it yields a value consumed by an ancestor whose chain eventually mutates Context.

A **composition** is observable iff at least one atom inside it mutates Context.

An atom or composition with no eventual effect on Context is **non-observable**.

> TODO: formal definition in the algebra layer.

## Consequence

Non-observable final interaction compositions are excluded from the Nu model. They violate the core premise: Context mutation. Two atom-level paths to observability fall out of the definition: **mutate**, or **yield a value into a mutating chain**.

A final composition with no mutation anywhere in its subtree is meaningless: every atom inside it is non-observable in place, because no ancestor chain ever lands a WRITE.

## What this forces

- **Refs are their own kind.** They are the only path to Context, hence the only path to observability.
- **Mutate vs yield is a structural split.** The two observability paths become two atom kinds: one that mutates (Command), one that yields (Query). The dichotomy is visible at every atom. Plus, hybrid variation **Action** (both mutates and yields value). There is no atom that neither mutates nor returns.
- **A Query-only final composition is meaningless.** Values evaporate with no mutating ancestor to consume them.
- **Action satisfies both paths.** An atom that mutates *and* yields fits either slot in the composition matrix without breaking observability.

## The observability matrix

The two paths are independent axes, not opposite poles. Crossing them gives four cells:

```
                 mutates: no        mutates: yes
yields: yes      (a) Query          (c) Action      observable
yields: no       (d) non-observable (b) Command
                     -> INVALID
```

a, b, c are the three live cells - each observable through at least one path. d is the only dead cell, and it is dead precisely because it is the *joint absence* of the other two. The opposite of mutation under observability is not value-return (that is itself a live path); it is d.

## Addressless collapse

Mutation lands only through a Ref in WRITE position. A mutating kind applied with no such Ref - *addressless*, e.g. over a value-node like a Literal - keeps only the observability its yield gives it:

- **Command** - no yield. Nothing observable remains -> **d -> INVALID**. It *voids*.
- **Action** - the mutate half evaporates, the yield survives -> **degrades to Query (a)**.

So: *without an address, Command voids and Action degrades.* `Literal([1,2,3]).append(4)` voids; `Literal([1,2,3]).pop()` degrades to a Query yielding `3`. A WRITE-position Ref is thus what makes an Action *be* an Action - lacking one, it falls back to its Query identity; only Command, having no yield, cannot survive the loss.

Forms ([03-structural/00-forms.md](../03-structural/00-forms.md)) inherit this: a method is offered iff its node avoids cell d - all Query and Action methods over a value-node, never a Command method.
