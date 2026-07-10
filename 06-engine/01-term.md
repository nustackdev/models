# Term

The primitive of layer 0. The node everything else is built from.

## Three things

A **Term** is exactly three things:

- **kind** - the Term's class. A Term class *is* a kind. `Add`, `Ref`, `Literal` are kinds.
- **children** - an ordered tuple of child Terms. Possibly empty.
- **payload** - intrinsic data carried by the node: a Ref's name, a Literal's value. Opaque to the engine.

Nothing else. No kind name registry, no protocol, no flags.

## Pure immutable data

A Term is a value. It is immutable, and it carries **no parent and no position**. A Term does not know where it sits, or what holds it.

That is deliberate. A value with no position is shareable: the same Term can sit in two places at once. Position is not intrinsic to a node; it is assigned by the structure that holds it. Identity comes from the **path**, introduced in [02-structure.md](02-structure.md).

## The kind carries attributes

A Term class is a thin bag of declarations. Attributes are declared in the class body and attach to the kind, not to an instance. The kind is the unit an Attribute is defined against. See [03-attribute.md](03-attribute.md).

## Construction is total

Building a Term builds a nested immutable value and nothing else. No store, no evaluation, no checks. It cannot fail. A malformed composition is still a real Term you can hold and inspect; rejection happens later and elsewhere ([07-metaprogramming.md](07-metaprogramming.md)).

To produce a variant - a Term like another but with different children - rebuild it. The original is untouched; immutability holds.
