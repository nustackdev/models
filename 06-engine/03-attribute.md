# Attribute

A named value on a Term class. Where a Term carries structure, an Attribute carries meaning.

## Three flavors

An **Attribute** is a named value attached to a kind. It has one of three flavors:

| Flavor          | Direction | What it is                                          |
| --------------- | --------- | --------------------------------------------------- |
| **declared**    | none      | a constant baked into the class. just data          |
| **synthesized** | bottom-up | own contribution, folded with the children's values |
| **inherited**   | top-down  | derived from the parent's value                     |

`declared` *is* a value. `synthesized` and `inherited` carry rules that compute one.

## A base case plus a step

The two computed flavors are each **a base case and a step** - because that is what a fold over a tree is: a place to stop, and a rule to move one node.

| Flavor      | Base case            | Step                                  |
| ----------- | -------------------- | ------------------------------------- |
| synthesized | a leaf (no children) | `combine(own, child_values)`          |
| inherited   | the root             | `derive(parent_value, parent, slot)`  |

The rule signatures (`program` is the Program in progress, `path` a node's identity):

```
synthesized   base(program, path)  -> own value
              combine(own, child_values) -> value

inherited     root(program, path)  -> value          (path is the root)
              derive(program, parent_path, slot, parent_value) -> value
```

A synthesized value at a node is `combine(base(node), [synthesized value of each child])`; at a leaf the child list is empty, so the fold bottoms out on its own. An inherited value is `root(node)` at the root, else `derive` of the parent's value.

- **`combine` is the one pure rule.** It gets no `program` handle, only `own` and the child values. It cannot read anything else, so it cannot break directionality - it stays a pure merge operator.
- **`derive` gets the parent path and the slot index.** That is what lets siblings inherit different values, and what lets an inherited attribute reach into a child's *synthesized* attribute in the same step. Inherited and synthesized meet in one `derive`, with no fourth flavor needed.

## Rules read other attributes

`base`, `root`, and `derive` get the `program` handle, so they can read other attributes - `on_loop` reads `has_async_only_atom`, and so on. Which attributes a rule reads is declared up front on the Attribute. The graph of those reads, and why it must stay acyclic, is [04-dependency-graph.md](04-dependency-graph.md).

## Declared attributes are not stored

A `declared` attribute is a schema constant: read straight off the class, never computed, never stored. A tree-wide declared attribute can register a default that any kind overrides in its body. Only the computed flavors - synthesized and inherited - produce values that get stored ([06-store.md](06-store.md)).
