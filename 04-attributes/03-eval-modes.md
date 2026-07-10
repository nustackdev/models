# Eval modes

Given a Nu tree, how do you run it? One question decides:

**Does any atom in the tree need an async context?**

Yes → tree runs on a loop. No → tree runs sync. Everything else is mechanical dispatch from two declared bools and the composition operator.

## The two declared bools: `requires_async` and `async_affinity`

Each kind declares its relationship to async with two bools.

| Attribute | What it says |
| --------- | ------------ |
| `requires_async` | the atom contains an async operation and must run on a loop |
| `async_affinity` | the atom is appropriate in an async context - fast and harmless there |

Three real cases fall out:

| Kind | `requires_async` | `async_affinity` | meaning |
| ---- | ---------------- | ---------------- | ------- |
| `Add` | false | true | runs anywhere |
| `HttpFetch` | true | true | async-only |
| `TimeSleep` | false | false | sync-only, async would block |

```python
class Add(Query):            requires_async = False; async_affinity = True
class HttpFetch(Query):      requires_async = True;  async_affinity = True   # httpx, only async impl
class BlockingFetch(Query):  requires_async = False; async_affinity = False  # requests.get, harms loops
class Sleep(Query):          requires_async = False; async_affinity = True   # time.sleep / asyncio.sleep
class Fetch(Query):          requires_async = False; async_affinity = True   # has both requests and httpx impls
```

`requires_async = true` with `async_affinity = false` is the one impossible combo - a one-line law. Sync affinity is never declared: it is just `not requires_async`.

The bools are about *appropriateness*, not impl count. `Add` is `async_affinity = true` because pure arithmetic is fine in either context, even though it has only one impl. `Sleep` is `async_affinity = true` because it picks `time.sleep` or `asyncio.sleep` per context. Same bools, different reasons internally.

A sync-only kind (`requires_async = false`, `async_affinity = false`) would harm an async loop if run there (blocking I/O, long CPU work). It can technically run inside a loop as a last resort - the loop calls it inline and stalls until it returns.

An async-only kind (`requires_async = true`, `async_affinity = true`) literally requires an event loop (anything built on `asyncio` primitives).

**Note on duality.** The bools aren't "which impls the kind ships." A kind can carry both sync and async impls and still be marked sync-only. `TimeSleep` may have both impls under the hood, but `requires_async = false; async_affinity = false` declares "use me in sync trees; running me in a loop is a last resort." `AsyncioSleep` is async-only. `Sleep` (or `Delay`) is the runs-anywhere kind that picks the appropriate impl per context. `BlockingFetch` exists as sync-only to manually enforce the sync path when that's the author's intent. Same impl-set, different bools - because the bools declare meaning, not capability.

## The synthesized folds and `on_loop`

Two synthesized attributes carry what a subtree forces:

- `has_async_only_atom` - folds `requires_async` over the subtree. It is the model's "needs a loop."
- `has_sync_only_atom` - folds `not async_affinity` over the subtree. A subtree holding an atom that only makes sense in sync.

`on_loop` is the per-node decision, an inherited bool threaded down from the root and re-resolved per child at a parallel Flow.

## The decision

```
                 [ given a Nu tree to run ]
                            |
                            v
         .------------------+------------------.
         |     has_async_only_atom at root ?   |
         '------+----------------------+-------'
                |                      |
               YES                     NO
                |                      |
                v                      v
         .------------.        .------------.
         | needs loop |        |  no loop   |
         '------+-----'        '------+-----'
                |                     |
                '----------+----------'
                           v
              [ walk tree, dispatch each node
                with inherited on_loop ]
                           |
       .-------------------+-------------------.
       |                   |                   |
       v                   v                   v
   .--------.         .--------.          .---------.
   |  atom  |         |   >>   |          |  | or & |
   '---+----'         '----+---'          '----+----'
       |                   |                   |
       v                   v                   v
   pick impl from      children in        per child:
   the bools and       order, each
   on_loop:            inherits           has_async_only_atom -> loop
                       on_loop            has_sync_only_atom  -> thread
   sync-only  -> sync                     runs-anywhere       -> parent's
   async-only -> async                                          on_loop
   runs-anywhere->matches
                on_loop
                                          join at this node
```

One real decision (the top diamond). The inherited bool `on_loop` flows down from the root, modified per-child only at parallel nodes.

### Atom dispatch matrix

Given an atom's bools and the inherited `on_loop`, which impl runs:

| atom kind | `on_loop = false` | `on_loop = true` |
| --------- | ----------------- | ---------------- |
| sync-only (`requires_async=false, async_affinity=false`) | sync impl | sync impl (inline, last resort) (warning) |
| async-only (`requires_async=true`) | (impossible) (error) | async impl |
| runs-anywhere (`requires_async=false, async_affinity=true`) | sync impl | async impl |

The `(impossible)` cell is unreachable: the top diamond forces `on_loop = true` whenever `has_async_only_atom` holds at the root, so an async-only atom never sees `on_loop = false`.

### Parallel per-child dispatch matrix

For each child of a parallel node, decide the child's `on_loop` from its subtree contents:

| Child subtree | child's `on_loop` |
| ------------- | ----------------- |
| `has_async_only_atom` | `true` (forced) |
| `has_sync_only_atom`, not `has_async_only_atom` | `false` (dispatch to thread) |
| neither | inherit parent's `on_loop` |

The third row is the only place `on_loop` propagation matters - the child's contents alone don't decide it.

### Parallel node shape

Once each child's `on_loop` is decided, the parallel node itself takes one of three shapes:

| Children's resolved `on_loop` | Parallel shape | Mechanism |
| ----------------------------- | -------------- | --------- |
| all `true` | async parallel | `gather` / `as_completed` over child tasks on the loop |
| all `false` | sync parallel | thread pool runs each child, results joined |
| mixed `true` and `false` | **hybrid** | loop drives async children; sync children dispatch to thread pool; results coordinated through a shared queue |

Hybrid is its own dispatch case, not a fallout. The async branches need the loop; the sync branches need threads to actually parallelize; both are running concurrently against the same parent. The mechanism is one async queue draining values from both the loop tasks and the executor jobs - see `nu/terms/nu.py::_apump_parallel`.

## Why parallel per-child dispatch needs `on_loop`

Two of the three child cases in the per-child matrix are forced by the child subtree alone:
- `has_async_only_atom` → child goes on the loop
- `has_sync_only_atom`, no async-only → child goes on a thread

The third - child has neither - is genuinely ambiguous. The child can run either way. The parent's `on_loop` decides: if a loop is already live above, send the child to the loop (cooperative, reuses infrastructure); otherwise send to a thread (parallelism without standing up a loop).

This decision per child is what produces the three parallel shapes (async, sync, hybrid). Hybrid in particular requires that some runs-anywhere children resolve to `on_loop = true` (because parent is on a loop) while children with `has_sync_only_atom` resolve to `on_loop = false` - the resolved states then diverge across siblings, and the parallel node coordinates both.

## Worked examples

### Pure compute, sequential

```
Add(2, 3) >> Store(ref, 5)
  no async-only anywhere -> on_loop = false
  Add and Store both runs-anywhere, on_loop = false
  -> walk and run each atom on the call stack
```

### Pure compute, parallel

```
Add(2, 3) | Add(4, 5)
  no async-only anywhere -> on_loop = false
  parallel per child: each is runs-anywhere, no has_async_only_atom inside
                      -> inherit on_loop = false -> dispatch to thread
  -> threads, join on results
```

### Async I/O, parallel

```
HttpFetch(url1) | HttpFetch(url2)
  has_async_only_atom -> needs loop
  parallel per child: each has_async_only_atom -> on_loop = true
  -> gather over both awaitables
```

### Mixed work, parallel (hybrid)

```
HttpFetch(url) | sum(big_array)
  has_async_only_atom -> needs loop
  parallel per child:
    HttpFetch has_async_only_atom -> on_loop = true
    sum has_sync_only_atom        -> on_loop = false (thread)
  -> hybrid: gather(http_branch, run_in_executor(sum_branch))
```

### Runs-anywhere child in a loop tree

```
Sleep(0.1) | HttpFetch(url)
  has_async_only_atom -> needs loop
  parallel per child:
    Sleep is runs-anywhere, no has_async_only_atom inside, parent on_loop = true
                                -> inherit on_loop = true, dispatch on loop
    HttpFetch has_async_only_atom -> on_loop = true
  -> gather(asyncio.sleep, http_fetch)
```

### Runs-anywhere child in a no-loop tree

```
Sleep(0.1) | Sleep(0.2)
  no async-only anywhere -> on_loop = false
  parallel per child:
    each is runs-anywhere, no has_async_only_atom inside, parent on_loop = false
                                -> inherit on_loop = false, dispatch to thread
  -> threads running time.sleep, join
```

### Sequential containing parallel

```
HttpFetch(url) >> (Compute1 | Compute2)
  has_async_only_atom -> needs loop
  outer >>: each child inherits on_loop = true
    HttpFetch -> on_loop = true
    inner |: per child
      Compute1 has_sync_only_atom -> on_loop = false (thread)
      Compute2 has_sync_only_atom -> on_loop = false (thread)
  -> loop runs HttpFetch, then dispatches Compute1+Compute2 to threads, joins
```

## What it buys

- **One question, one answer** - tree needs a loop iff `has_async_only_atom` holds at the root. Everything else is mechanical lookup.
- **Two bools about appropriateness** - `requires_async` and `async_affinity` say where the kind belongs, not which impl methods exist. `Add` and `Sleep` are both runs-anywhere for different internal reasons, same model role.
- **Hybrid as a first-class shape** - mixed-context parallels coordinate loop tasks and thread-pool jobs through one shared queue. Not a fallout; a deliberate dispatch case alongside async-parallel and sync-parallel.
- **Inherited state where it earns its place** - `on_loop` matters only for runs-anywhere children of parallels; everywhere else the local subtree decides.

Implementation choices (loop vs thread placement, executor reuse, join mechanism) are not model concerns.
