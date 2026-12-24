# Problem statement

Based on public sources only; IDs point to the [evidence log](evidence-log.md). Nobody has been interviewed.

## Scope

This is a technical study with a working end-to-end system. It is not a product, and it does not claim that analysts asked for it.

## User

A dispute or operations analyst at a fictional Colombian fintech that issues a wallet or card. Consumers who bought online ask the issuer to reverse the payment. The fictional policy sends some of those requests to human review, and only those are studied here.

The analyst checks three things: the content of the request, the deadlines, and whether the merchant already refunded. The analyst does not judge the merits, such as whether the product was really defective (E07).

## Pain

A case can change after it has been analyzed. The merchant refunds directly, the consumer corrects the amount or withdraws the request, or the rules change. An approval given on the earlier facts can then pay the consumer twice, pay the wrong amount, or block a reversal that is due.

The best-documented case is the merchant refund. The decree has an article for it (E01), Colombia's e-commerce chamber asked for a rule against double payouts (E05), a US examiner describes issuers finding out too late (E17), and from April 2027 Visa, which has a commercial interest, will make issuers net merchant credits up to the day of processing (E21).

## Impact

- **Per case:** up to the full amount of the purchase, paid twice or wrongly withheld.
- **For the analyst:** probably rework, which is our assumption. A former dispute lead at a European issuer, now at a vendor, does describe backlogs that outgrew the team (E33).
- **For the issuer:** penalties for breaching the procedure (E01, art. 2.2.2.51.14) and handling costs. One vendor-sponsored study, with a commercial interest, puts these at US$9.08–10.32 per dispute, outside Colombia (E23).
- **In total: unknown.** No public figure counts reversal requests in Colombia (E10).

## Metric

Two kinds of error, each in Colombian pesos and as a share of cases:

1. money moved that the applicable policy did not support;
2. valid reversals wrongly denied, underpaid or late.

Needless re-approvals, model cost and time from approval to execution are reported next to them. A system that never pays scores perfectly on the first measure and fails the second.

Because nobody knows how often cases change, results also include **break-even points**: the change rate above which a stricter strategy avoids more loss than it costs.

## What we do not know

- How long an approved reversal waits, and how often cases change meanwhile ([H2](hypotheses.md#h2)). Both are parameters of the experiment, not findings.
- Which requests real issuers send to a person ([H3](hypotheses.md#h3)). The fictional policy decides that here.
- Whether an LLM reads these requests better than a structured form plus rules ([Q13](../open-questions.md#q13)).
- Whether analysts see any of this as a problem.

This page therefore describes a documented way for the process to fail. It does not claim a proven need among analysts.
