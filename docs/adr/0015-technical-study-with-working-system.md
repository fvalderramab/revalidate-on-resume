# 0015. Run a technical study on a working end-to-end system

Status: accepted, 2026-12-24

## Context

Discovery found good evidence that a merchant refund can collide with an open reversal ([H1](../discovery/hypotheses.md#h1)). It found none for how long approvals wait (H2), mixed evidence that a person approves each reversal (H3), and a direct contradiction of the idea that the analyst judges the merits (H6). That does not support a product claim.

## Decision

- The project is a technical study. It claims no demand, no time saved and no new mechanism. **The contribution is the measured comparison of five strategies.**
- It still delivers a working system from request to closing, with approval pages, traces and a demo.
- **H2** is an unvalidated assumption. Pause length and change rate are parameters, and results include break-even points.
- **H3** limits the scope to cases the fictional policy sends to human review.
- **H6** is dropped. The analyst checks the request's content, the deadlines and prior refunds.

## Consequences

- Conclusions take the form "above this change rate, this strategy is worth its cost", never "issuers need this".
- The LLM has to beat a structured form plus rules to stay in intake ([Q13](../open-questions.md#q13)).
- Interviews would help choose realistic ranges, but nothing depends on them.
