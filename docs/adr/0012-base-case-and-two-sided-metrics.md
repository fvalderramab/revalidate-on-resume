# 0012. The base case is the unit of analysis, and errors are measured both ways

Status: accepted, 2026-12-23

## Context

Running the same case three times does not give three independent results. Counting runs instead of cases makes a result look more certain than it is. Separately, a system that never pays would win on "money wrongly paid" alone.

With zero failures observed, this is the most that can be claimed, at 95% confidence (exact one-sided bound):

| Independent base cases | True failure rate could still be up to |
|---|---|
| 20 | 13.9% |
| 60 | 4.9% |
| 100 | 3.0% |
| 149 | 2.0% |
| 299 | 1.0% |

## Decision

- **The base case is the unit.** Repeated runs are summarized within each case, and intervals resample cases, not runs.
- **Both errors are primary:** money moved that the applicable policy did not support, and valid reversals wrongly denied, underpaid or late.
- Needless re-approvals, cost and latency are reported beside them, per scenario.
- Break-even points are calculated from those results, over stated ranges of pause length and change rate ([Q14](../open-questions.md#q14)). They are conditional on assumptions and never presented as real-world rates.

## Consequences

- With 60 base cases and no failures, the claim is "below about 5%", never a lower figure based on 180 runs.
- Cases generated from one template are not independent either. The number of distinct templates matters as much as the number of cases.
- Showing that V4 is no worse than V3 by a margin of one point would need around 300 independent cases. The sample size and margin are [open](../open-questions.md#q7).
