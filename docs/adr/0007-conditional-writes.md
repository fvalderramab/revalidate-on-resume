# 0007. Execute with conditional writes and measure the window that remains

Status: accepted, 2026-12-23

## Context

Every strategy checks first and writes later. Something can change in between, however good the check is. Killing the process or losing a reply can also repeat a write.

## Decision

1. **Where the target service allows it, the write carries the version it expects** and is rejected if that version has moved. This applies to everything inside the issuer's own ledger.
2. **Where another institution is involved, the leftover window is documented and measured**: how long it lasts, and how often a change injected at random lands inside it.
3. **Every write carries an idempotency key** built from case, action, amount and approval. The key is stored before the step that executes. After an unknown outcome, the retry uses the same key.

## Consequences

- "No money wrongly moved" can only be claimed up to the measured window.
- The simulated services must accept idempotency keys. In one study, [offering a key on every write cut duplicates from 28% to 4%](https://arxiv.org/abs/2609.29095), while the agent framework barely mattered.
- The merchant's funds are at another institution, and the decree places a single check per request at the moment of reversal (art. 2.2.2.51.8). How strategies that re-read every source should treat it is [open](../open-questions.md#q8).
