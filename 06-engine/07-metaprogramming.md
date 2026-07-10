# Metaprogramming

Attributes are values that live on a Program. Meta-tools are processes that run over it. None of them mutate it.

## Three tools

| Tool        | Shape                  | What it does                                  |
| ----------- | ---------------------- | --------------------------------------------- |
| **walk**    | Program -> nodes       | enumerate the positions                       |
| **rewrite** | Term -> Term           | rebuild it: constant folding, simplify        |
| **gate**    | Program -> verdict     | run validity rules, judge well-formedness     |

- **walk** enumerates paths, root first. The basis of every traversal.
- **rewrite** maps a Term to a new Term, before compile - identity elimination, constant folding. The input is untouched; immutability means a rewrite is always a fresh value.
- **gate** runs a set of rules over every node, each rule a predicate that reads the attributes compile already computed and yields any violations. The composition matrix, slot rules, the refused scalar-fed-by-stream edge are all rules in a gate.

## A verdict is not stored

A gate produces a **verdict** - the violations it found - and **returns it to the caller**. It is not written into the Program. Validity is not a value on the tree; the tree never carries "am I valid". It is the output of running a gate, and it lives only as long as the caller holds it.

This is why construction stays total. Layer 0 never rejects anything; a malformed program is a real object you can hold, inspect, and analyze. Rejection is a layer-1 policy: a `validate` step runs a gate and raises if the verdict is non-empty. That is the one place a program gets refused, and it is a choice made above the engine, not by it.

The one exception is a cyclic attribute-dependency graph. That is not a gate verdict to weigh; it is a structural impossibility, caught when the schema is finalized ([04-dependency-graph.md](04-dependency-graph.md)), and it raises right away.
