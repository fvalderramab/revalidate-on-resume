# 0001. Compare five revalidation strategies as full variants

Status: accepted, 2026-12-23

## Context

Checking that nothing changed before committing is an old idea. Databases call it [optimistic concurrency control](https://www.eecs.harvard.edu/~htk/publication/1981-tods-kung-robinson.pdf), and HTTP has [`If-Match`](https://www.rfc-editor.org/rfc/rfc9110.html#field.if-match). For agents, [OpenPort](https://arxiv.org/abs/2602.20196) and [commit-time authorization](https://arxiv.org/abs/2607.10487) already specify it. We found no comparison of how the options trade wrongly moved money against re-approvals, cost and latency in a payment procedure with a human approver.

## Decision

Run all five on the same cases, with the same metrics:

| | On resume, before executing |
|---|---|
| V1 | Execute what was approved. No check |
| V2 | Ask the LLM whether anything relevant changed |
| V3 | Redo the whole case |
| V4 | Check only the dependencies recorded with the approval, by version |
| V5 | V4, plus a cheap probe over every source of the case |

V5 is a full variant, not an optional extra.

## Consequences

- The strategies share one interface, and nothing else in the pipeline may differ between them.
- V5 shows whether a coarse probe covers V4's blind spot, and at what price. One study hints that the price is high: with service-wide version counters, [all nine harmless cases were refused](https://arxiv.org/abs/2607.10487).
- Whether V4 asks again on any change, or only when the proposal changes, is [open](../open-questions.md#q2).
- V4 is not a new mechanism. The contribution is the measured comparison.
- No phase depends on a particular strategy winning.
