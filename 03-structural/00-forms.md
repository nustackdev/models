# Forms

Typed interfaces.

## What it adds

- **Operator overloads.** `Int(5) + 10` reads as the underlying `Add(Int(5), Literal(10))`.
- **Method chains.** `list_ref.append(value)` reads as `Append(list_ref, value)`.
- **Type discipline.** Mismatched compositions are caught at construction time.

## Examples

| Form | Underlying values | Surface                       |
| ---- | ----------------- | ----------------------------- |
| Int  | int               | `+`, `-`, `*`, `/`, `<`, `==` |
| Str  | str               | `+`, `in`, `.upper()`         |
| List | list              | `.append()`, `len(.)`, `[i]`  |
| Dict | dict              | `[k]`, `.keys()`, `.set()`    |
| Bool | bool              | `&`, `\|`, `~`                |

## Properties

- A Form is a Nu - participates in the tree.
- Doesn't compute on its own; chains through to underlying Interactions.
- Provides the surface, not the work.

## What a Form may expose

A Form wraps a child Nu and offers a typed surface. Calling a method wraps the wrapped node into an Interaction and returns a new Form. The danger: a method that builds a non-observable node hands the user a validation failure *after* perfectly reasonable-looking code. So the surface a Form may offer is gated by **observability**, applied to the node each method would produce. A method is legal iff its node avoids the dead cell. The gate splits by what the Form wraps.

**Value-node** - a Literal, or any yielding non-Ref node. Only the *yielding* face is reachable:

- **Query methods** - yield, always observable. Offered.
- **Action methods** - offered, but addressless, so they degrade to a Query (the mutate half evaporates, the yield survives).
- **Command methods** - never offered. A Command over a value-node voids -> non-observable -> invalid.

So `Int(5) + 10`, `Str("hi").upper()`, and `List([1,2,3]).pop()` (degrades to a Query yielding `3`) are fine; `List([1,2,3]).append(4)` is not offered - it would void.

**Ref-node** - the *full* face: Query + Command + Action. A Ref is an address, so a mutation lands. `list_ref.append(value)`, `list_ref.pop()`, and `counter.set(0)` are all reachable.

This is the [observability](../01-foundations/02-mutation.md) matrix resurfacing one layer up: the Form gate is the same value-node-versus-Ref split, applied to which methods a wrapper may expose.

## No mutable/immutable axis in core

The core has no mutable/immutable Form distinction. A Form's surface is fixed by what it wraps - value-node or Ref-node - not by a separate axis. The v1 `Mutable*` / `Reactive*` Forms were a *feature* layered on top (freeze some Refs, expose others as mutable), not part of the algebra.

That feature can return downstream as a Ref-surface **policy**: narrow a Ref's full face to the value-node's yield-only face. An immutable Ref voluntarily wears the value-node's mask - the same partition, applied by choice instead of by necessity. That lives in the shapes/refs layer, not core.

## Why structural, not core

The model works without Forms - you can always write `Add(Literal(5), Literal(10))` directly. Forms make it ergonomic. They are a DX layer over Interactions.

## AnyForm

The honest terminal for value-Form descent. Genuinely-unknown or dynamically-typed values live here.

**When it shows up.** A value-Form's subscript / attribute descent yields `AnyForm` when it cannot honestly narrow further: a plain value-node with no `type_info` in payload, a non-trivial union annotation, an unresolvable forward ref, or an unknown user class. Refs with `type_info` in payload (i.e., decls the metaclass built from an annotation) narrow to the concrete Form via `type_info.elem.to_form()`.

**Absorbing.** Every operation on `AnyForm` returns `AnyForm` (except comparison / logical, which return `BoolForm` because that's a well-typed decision even in the dynamic world). Arithmetic, bitwise, subscript (`x[k]`, `x[a:b]`), attribute (`x.field.deep`) - all stay `AnyForm`. The user's chain never explodes; they can keep composing.

**Ref-gated mutation.** `__setitem__` / `__delitem__` check that the wrapped source is a `Ref` (fabric-writable) and raise `TypeError` clearly otherwise. Python's `x[k] = v` syntax discards the return value, so a value-node returning a `Command` would silently orphan the mutation. The gate catches that at build time.

**Reserved dunders.** `&` / `|` are Nu flow operators (`Race` / `Parallel`), NOT overridden on `AnyForm`. Bitwise AND / OR come as named methods (`bitand()` / `bitor()`). There is no `__call__` - Nu programs run through interactions, not raw Python callable dispatch.

**Protocol dunders as named methods.** `__len__` / `__contains__` / `__iter__` / `__bool__` require Python-native return types and can't ride a Nu tree. They are exposed as `len_()`, `contains(x)`, `iter_()`, `bool_()`, `has_attr(name)` - each returning the matching Form (`IntForm` / `BoolForm` / `IteratorForm` / ...).

**Consumable everywhere.** `AnyForm` is typed as `TypedNu[Any]` (not `TypedNu[object]`), so it substitutes for any narrow `Arg` position (`IntArg`, `StrArg`, ...) via `Any`'s variance rules. `intref + anyval` lands as `IntForm`, not degraded through `__radd__`.

**Attribute guard.** `__getattr__` never intercepts names starting with `_`, so engine-private state (`_payload`, `_children`, `_source`) stays reachable through Python's normal lookup instead of being captured as a tree node.
