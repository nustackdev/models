# Nu model

The Nu programming model. Layered docs from abstract motivation down to concrete attributes.

## Layers

- [00-abstract/](00-abstract/index.md) - high-level intro: motivation, two citizens, context.
- [01-nu/](01-nu/index.md) - Nu as an implementation of the interaction model: atom vs composition, observability, kinds.
- [02-atoms/](02-atoms/index.md) - the Nu kinds made concrete: Ref, Query, Command, Flow, Span.
- [03-structural/](03-structural/index.md) - structural layer over the model: Forms (typed values).
- [04-attributes/](04-attributes/index.md) - attributes on a Term: algebra, effects, eval modes, cardinality, exec order.
- [05-meta/](05-meta/index.md) - operations on Nu trees themselves: transformations, equivalence.
- [06-engine/](06-engine/index.md) - layer-0 underneath Nu: the structural floor (Term + Attribute). theory-backed (attribute grammars, order-sorted algebra, term rewriting).
- [07-runtime/](07-runtime/index.md) - runtime mechanics and conveniences: concepts, phases, Context protocol, sentinels.
- [08-domains/](08-domains/index.md) - optional addons on top of Nu core. Each is a self-contained DSL + Ref blueprints. Shapes is the first.
