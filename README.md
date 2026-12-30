# Models

The models nustack is built on.

We start from a model: a few primitives and the rules they follow. Then we implement it, and build applications on top of the implementation. A model is not tied to any code: it holds even if the code is rewritten, and anyone can implement it.

```text
model  →  implementation  →  application
```

| Model | What | Implemented in |
| --- | --- | --- |
| [Interaction model](interaction-model/README.md) | Programs as interactions with the world | [nu](https://github.com/nustackdev/nu) |
| [Virtual structures](virtual-structures/README.md) (WIP) | Structures that exist only as a view over flat storage | [virtuals](https://github.com/nustackdev/virtuals) |
| [Reflective cell model](reflective-cell-model/README.md) (WIP) | A reflective system, built from cells that can change the cells it is made of | [nucell](https://github.com/nustackdev/nucell) |
| [softstone](softstone/README.md) (WIP) | A design language | [softstone](https://github.com/nustackdev/softstone) |

[nuspace](https://github.com/nustackdev/nuspace), a platform for knowledge work, is the application built on all of them.
