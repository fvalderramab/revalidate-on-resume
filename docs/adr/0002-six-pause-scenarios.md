# 0002. Test six pause scenarios

Status: accepted, 2026-12-23

## Context

The experiment changes the world while an approval is pending. The changes must be realistic, and at least one must target the known weakness of the strategy we expect to do well.

## Decision

| | Scenario | Open point |
|---|---|---|
| 1 | The merchant already refunded | Is a second payment "wrong" under the decree? [Q3](../open-questions.md#q3) |
| 2 | New evidence arrives | Which evidence can change an issuer's decision? [Q6](../open-questions.md#q6) |
| 3 | A deadline passes | Which deadline, and does it cancel the right? [Q4](../open-questions.md#q4) |
| 4 | The policy changes | Which version governs an open case? [Q5](../open-questions.md#q5) |
| 5 | Nothing changes | None. This is the control for needless re-approvals |
| 6 | Something changes outside the recorded dependencies | How is that defined fairly? [Q1](../open-questions.md#q1) |

## Consequences

- Reading the decree showed that five of the six need a sharper definition before any code. Phase 1 starts there.
- Each scenario needs a written expected outcome for each policy version.
- Results are reported per scenario. An average across scenarios would only reflect how many of each we chose to run.
