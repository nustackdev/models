# Sentinels

Special values that propagate through Query chains alongside ordinary values.

## Two sentinels

| Sentinel | Meaning                | Originates at                       |
| -------- | ---------------------- | ----------------------------------- |
| EMPTY    | the location is absent | a Ref pointing nowhere              |
| INVALID  | invalid operation      | operation applied on an EMPTY value |

Both are first-class values, not exceptions.

## Propagation rule

If any operand of a Query is EMPTY or INVALID, the Query returns INVALID. Sentinels collapse to INVALID upward through the chain.

**Exception:** sentinel-check ops (`IsEmpty`, `IsInvalid`) bypass propagation - they accept any value and return Bool.

## In streams

In a Stream, a sentinel is just one yielded value. The stream consumer decides what it means per element.

## Why sentinels matter

They make absent / invalid values **part of the value space**. No null-checks scattered through user code; the propagation rule handles it. The evaluator can short-circuit sentinel-bearing branches automatically.
