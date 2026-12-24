# revalidate-on-resume

A person approves a payment reversal. Before it runs, the merchant refunds the customer directly. Should the approval still count?

This is a technical study of that moment, built around a working system: **when the world changes while a human approval is pending, which revalidation strategy avoids moving money wrongly without too many repeat approvals, too much cost or too much delay?**

> **Status: Phase 0, discovery, is complete.** There are documents and decisions here, and nothing to run yet. Phase 1 is next in the [roadmap](docs/ROADMAP.md).

## The setting

A fictional Colombian fintech issues wallets and cards. Colombian law lets consumers reverse online payments in five situations, such as fraud or a product that never arrived ([Ley 1480 de 2011, art. 51](https://normograma.dian.gov.co/dian/compilacion/docs/ley_1480_2011.htm), and [Decreto 587 de 2016](https://www.mincit.gov.co/mincit_files/mincit/7f/7fd12b9a-7f0d-4171-9966-32fa7a167c49.pdf)). The payment companies involved have 15 business days to complete the reversal, and a lot can change in that time. The first version covers three of the five: fraud, product not received and defective product.

The planned system is a LangGraph workflow that helps an analyst with these requests. An LLM extracts facts with citations, versioned code applies the policy, a person approves, and code executes. The plan includes approval pages, traces and a demo, so the study runs on a complete flow. It is not a product, and it makes no claim about demand or time saved.

## What will be compared

| | When the approval comes back, before paying |
|---|---|
| V1 | Execute what was approved, with no check |
| V2 | Ask the LLM whether anything relevant changed |
| V3 | Redo the whole case |
| V4 | Check only what the approval depended on |
| V5 | V4, plus a cheap look at every source of the case |

Each one faces six situations: the merchant already refunded, new information about the request arrived, a deadline passed, the policy changed, nothing changed, and something changed that the approval had not recorded.

Two kinds of error matter: money moved wrongly, and valid reversals denied, underpaid or late. Counting only the first would reward a system that never pays.

How long approvals wait, and how often cases change meanwhile, is not known. Both are parameters of the experiment, and the results will include **break-even points**: how often cases must change before a stricter strategy is worth its cost.

## What discovery found

Desk research only. Nobody has been interviewed.

- **The collision is documented.** Colombia's e-commerce chamber, a US bank examiner and Visa (which has a commercial interest) all describe refunds that overlap with a dispute.
- **The long wait is not.** No public source says how long an approved reversal waits at an issuer, so it stays an unvalidated assumption.
- **The issuer does not judge the merits.** Colombia's trade ministry says it checks the content of the request, so the analyst here checks content, deadlines and prior refunds. Whether an LLM beats a structured form plus rules at that is [an open question](docs/open-questions.md#q13).

Details: [problem statement](docs/discovery/problem-statement.md) · [process map](docs/discovery/process-map.md) · [hypotheses](docs/discovery/hypotheses.md) · [evidence log](docs/discovery/evidence-log.md) · [decisions](docs/adr/README.md) · [open questions](docs/open-questions.md)

## What is synthetic

Everything in the scenario is invented: the fintech, its analysts and customers, the merchants, the cases and the amounts. Results will describe a simulator, not real error rates or real losses. No data or material comes from any employer, client or real customer.

## Related work

Checking that nothing changed before committing is **not a new idea**, and this project does not claim a new mechanism. V4 is an existing idea applied to one procedure.

| Work | What it already does |
|---|---|
| [Optimistic concurrency control](https://www.eecs.harvard.edu/~htk/publication/1981-tods-kung-robinson.pdf) (1981), [HTTP `If-Match`](https://www.rfc-editor.org/rfc/rfc9110.html#field.if-match) | Validate at commit that what was read has not changed |
| [approval-drift](https://github.com/humayuntanwar/approval-drift) | Changes a shopping order right after approval and tests whether an agent notices. Compares two versions of a guard and counts needless re-approvals |
| [OpenPort Protocol](https://arxiv.org/abs/2602.20196) | Specifies a hash of the relevant state, bound to the draft and checked again at execution, much like V4 |
| [Commit-time authorization](https://arxiv.org/abs/2607.10487) | Formalizes the check, tests four defenses on agent workflows, and warns about dependencies nobody declared |
| [Guarded Commits](https://arxiv.org/abs/2610.00037) | Makes human approval part of the transaction and returns to the person when a condition for reusing it fails |
| [Approved Too Late](https://arxiv.org/abs/2608.26306) | Measures how approvals by LLM judges go stale in self-adaptive systems |

Nearby problems: swapping the action after approval ([Loopjacking](https://arxiv.org/abs/2609.21081)), reusing an old approval in a later session ([When Consent Outlives Context](https://arxiv.org/abs/2609.33910)), charging once per approval when a reply is lost ([AID-Guard](https://arxiv.org/abs/2608.21159)), and scoring agents by the money that moved ([FinalityBench](https://arxiv.org/abs/2609.04706)). Except for Approved Too Late, accepted at a conference, the 2026 papers here are preprints.

**The contribution is the measured comparison**, in a setting we did not find covered:

- **pauses of varying length**, up to simulated weeks, instead of a change at the moment of approval;
- **a human analyst in a regulated process**, where denying or delaying a valid payment is also an error;
- **durable resume**, so the process can die during the pause and must not pay twice;
- **selective against full revalidation**, from no check at all to redoing the case.

The search was not exhaustive and will be repeated before anything is published.

## Legal notice

This is a technical project, not legal advice. The policy is a simplified reading of the law, and the English explanations are ours. Only the official Spanish texts are valid.

## License

[MIT](LICENSE)
