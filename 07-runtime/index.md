# Runtime

The mechanics and conveniences of running Nu. Loosely coupled to `06-engine/` (the structural floor) - the model layer (`00-` through `05-`) says *what* Nu is; this layer says *how* it runs and what conveniences come with it.

## Docs

1. [00-concepts.md](00-concepts.md) - the four moving parts: Term, Context, Program, Runtime. Plus the atom contract.
2. [01-phases.md](01-phases.md) - the 5-phase lifecycle: construct, rewrite, compile, validate, evaluate. Mapping to standard PL phases.
3. [02-context-protocol.md](02-context-protocol.md) - Context lookup protocol: type, tags, predicates. Specificity fallback, eager / lazy bindings, immutability, attributes side channel.
4. [03-sentinels.md](03-sentinels.md) - EMPTY and INVALID sentinels: absent and invalid values as first-class members of the value space, with propagation through Query chains.
