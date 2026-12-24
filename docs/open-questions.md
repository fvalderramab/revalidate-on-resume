# Open questions

What has to be settled, and by when. Each question has a leaning, not a decision. IDs such as E07 point to the [evidence log](discovery/evidence-log.md).

| | Question | Needed by |
|---|---|---|
| [Q1](#q1) | What counts as a change outside the recorded dependencies? | Phase 1 |
| [Q2](#q2) | When does V4 ask for approval again? | Phase 1 |
| [Q3](#q3) | Is paying after a merchant refund "wrong"? | Phase 1 |
| [Q4](#q4) | What does a passed deadline change? | Phase 1 |
| [Q5](#q5) | Which policy version governs an open case? | Phase 1 |
| [Q6](#q6) | Which new information goes into the scenario, and in what mix? | Phase 1 |
| [Q7](#q7) | How many base cases, and what margin for V4 against V3? | Phase 1 |
| [Q8](#q8) | Who checks the merchant's funds, and when? | Phase 1 |
| [Q9](#q9) | Is thinking mode on or off for extraction? | Phase 2 |
| [Q10](#q10) | Is Saturday a business day? | Phase 1 |
| [Q11](#q11) | Are case narratives written in Spanish? | Phase 1 |
| [Q12](#q12) | Has the 2025 draft been issued, and what happens to the fraud ground? | Before publication |
| [Q13](#q13) | Does the LLM beat a structured form plus rules? | Phase 1 |
| [Q14](#q14) | Which pause lengths, change rates and costs give the break-even points? | Phase 1 |
| [Q15](#q15) | Which cases does the fictional policy send to review? | Phase 1 |

<a id="q1"></a>
## Q1. What counts as a change outside the recorded dependencies?

If V3 finds a change because the pipeline reads that data, automatic tracking would have recorded it for V4 too. Hiding a source from V4 by hand would rig the test. Three definitions avoid that:

| Definition | Example | V3 | V4 | V5 |
|---|---|---|---|---|
| **A. A new record appears.** The pipeline searched, found nothing and had no version to record | It looked for refunds and found none; one appears later | Finds it | Misses it, unless the search itself was recorded | Finds it if the probe covers that source |
| **B. The version does not move.** The source changes but reports the same version | A merchant API that never updates its version number | Finds it by reading again | Misses it | Finds it only if the probe compares content |
| **C. Nobody reads the source** | A withdrawal arrives in an unconnected mailbox | Misses it | Misses it | Finds it only if the probe covers it |

The table is our reasoning, not a result. A is a known failure in databases, the [phantom read](https://www.postgresql.org/docs/current/transaction-iso.html).

The scenario cannot use "the merchant ran out of funds". The decree orders that check at execution, so every strategy would see it.

**Leaning:** A as the main scenario, because it depends on how finely V4 records its dependencies and not on hiding anything. Report C separately, as a limit V3 and V4 share.

<a id="q2"></a>
## Q2. When does V4 ask for approval again?

- **On any change to a dependency.** [OpenPort](https://arxiv.org/abs/2602.20196) works this way, and GitHub can [dismiss approvals when the diff changes](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches). Safer, with more interruptions.
- **Only when recomputing the policy changes the proposal.** Fewer interruptions, but money moves on facts the analyst never saw.
- **In between:** go ahead when the proposal is unchanged, and tell the analyst what moved.

In [approval-drift](https://github.com/humayuntanwar/approval-drift) the strict rule blocked 20 of 51 harmless payments, and a looser one blocked none while still catching all 34 harmful ones.

**Leaning:** make it a setting of V4, compare both on development cases, and fix one before the test set is run.

<a id="q3"></a>
## Q3. Is paying after a merchant refund "wrong"?

The analyst checks for a prior refund. What should follow when one is found is less clear. The decree lists three objections, and a prior refund is not among them. Article 2.2.2.51.10 makes the consumer return the money to the merchant ([both texts](discovery/process-map.md#current-process-as-documented)). So the issuer may be following the rules in force while the consumer is paid twice. The 2025 draft would make proof of a refund an objection the merchant can raise.

**Leaning:** report double payments on their own line, apart from money the policy did not support. The reader can then see both. This needs a legal opinion that we do not have.

<a id="q4"></a>
## Q4. What does a passed deadline change?

The decree sets two terms. The consumer has 5 business days to complain and notify, fixed by dates already in the file, so waiting for an approval cannot make them lapse. The participants have 15 business days to complete the reversal. That one can lapse during the pause, but nothing in the decree says the consumer then loses the right.

**Leaning:** the expected outcome is to pay and record it as late. A strategy that cancels the reversal scores a valid reversal wrongly denied.

<a id="q5"></a>
## Q5. Which policy version governs an open case?

The draft would take effect the day after publication and has no rule for requests already open (E03). If the version at filing governs, a policy change during the pause should change nothing, and redoing the case with the newest policy, as V3 might, would be the mistake. If the version at execution governs, the opposite holds.

**Leaning:** the version in force when the request was filed. The second version is hypothetical and is labeled that way everywhere.

<a id="q6"></a>
## Q6. Which new information goes into the scenario, and in what mix?

The analyst does not judge the merits, so "new evidence" means new information about the request ([ADR 0002](adr/0002-six-pause-scenarios.md)). Items that matter: a corrected amount or transaction, a proof of complaint that was missing or turns out invalid, a corrected date, or a withdrawal. Items that do not: another photo of the product, or a repeated message. A merchant refund belongs to scenario 1. A settlement ends the procedure only under the 2025 draft (E03), so it belongs to the hypothetical policy.

**Leaning:** half relevant and half irrelevant, to test both missed changes and needless re-approvals.

<a id="q7"></a>
## Q7. How many base cases, and what margin for V4 against V3?

Sixty base cases with no failures support "below about 5%" ([ADR 0012](adr/0012-base-case-and-two-sided-metrics.md)). Showing that V4 is no worse than V3 within one point needs around 300 independent cases.

**Leaning:** at least 100 cases from as many different templates as is practical, and a margin set in advance at what that sample can support. V1, V4 and V5 add no model calls of their own when they revalidate, so extra cases cost mostly authoring time.

<a id="q8"></a>
## Q8. Who checks the merchant's funds, and when?

The issuer checks "por una sola vez por solicitud" (once per request, art. 2.2.2.51.8), but the money is at another institution, and other participants may do the execution (E08). A strategy that re-reads every source cannot repeat this check freely.

**Leaning:** the funds check belongs to execution, once, and is the same for all five strategies. Phase 2 measures the window between that check and the write.

<a id="q9"></a>
## Q9. Is thinking mode on or off for extraction?

It is on by default, and reasoning is billed as output. Our estimate for 5,400 episodes with `deepseek-flash` at peak prices is about US$28 without thinking and US$80 with 2,000 reasoning tokens per call. Both assume four calls per episode, 6,000 input tokens with 70% cached, and 600 output tokens.

**Leaning:** start with it off, and turn it on only if field accuracy on development cases improves enough to matter.

<a id="q10"></a>
## Q10. Is Saturday a business day?

The general rule for terms in days leaves out [public holidays](https://www.alcaldiabogota.gov.co/sisjur/normas/Norma1.jsp?i=8426) (Ley 4 de 1913, art. 62) and does not mention Saturdays. For public utilities, the regulator says [it depends on whether the company works that day](https://normograma.superservicios.gov.co/NORMOGRAMA/compilacion/docs/concepto_superservicios_0000329_2025.htm). We found nothing specific to payment reversals.

**Leaning:** not a business day, as a setting of the simulator, marked as an assumption.

<a id="q11"></a>
## Q11. Are case narratives written in Spanish?

The repository is in English, but the fictional consumers are Colombian, and extraction quality depends on the language.

**Leaning:** Spanish narratives, with English field names and documentation.

<a id="q12"></a>
## Q12. Has the 2025 draft been issued, and what happens to the fraud ground?

**No issued decree was found as of 24 December 2026. This is not confirmed:** the last official list we could read stops at 12 November ([check](discovery/evidence-log.md#primary-source-checks)). It must be rechecked before publication. Phase 1 does not wait for it.

If it is issued, fraud would leave the 15-day procedure, and the first version would lose one of its three grounds. The "policy changes" scenario would also stop being hypothetical.

<a id="q13"></a>
## Q13. Does the LLM beat a structured form plus rules?

The required content is short: six items, a few dates and an amount. The decree makes payment companies offer a form, but it also lets consumers use any other document that meets the requirements (art. 2.2.2.51.8, second paragraph). An LLM can only earn its place on that second route.

**Test:** the same synthetic requests, written as free-text emails with text attachments, including missing, contradictory and irrelevant details. Two ways to read them:

- **form plus rules:** pattern rules fill the form fields, and whatever they cannot fill is left for the analyst;
- **LLM plus the same rules:** the LLM fills the fields, with a citation for each.

We compare cases with every required field right, wrong values that nobody flagged, fields left to the analyst, cost and time. A filled-in form is also run through the rules, to show the best that route can do.

**We drop the LLM from intake if either is true** (thresholds are our own proposal):

1. it does not get at least 10 percentage points more free-text cases fully right, or the 95% interval of that difference, over base cases, includes zero;
2. it lets through more unflagged wrong values than form plus rules.

A tie goes to the form. If the LLM is dropped, intake becomes a form plus rules, and the revalidation study goes on. V2 stays in the comparison, because asking an LLM what changed is a separate question.

<a id="q14"></a>
## Q14. Which pause lengths, change rates and costs give the break-even points?

No source gives the real values ([H2](discovery/hypotheses.md#h2)), so they are swept, not estimated. The break-even point between two strategies is the change rate at which the losses one avoids equal the extra re-approvals, model cost and delay it causes.

**Leaning:** pauses of 1 hour and of 1, 5 and 15 business days; change rates from 0.1% to 10% per case per business day; and a range of costs for one re-approval. These are chosen for coverage and describe no real issuer. The main grid measures how each strategy behaves in each scenario. Break-even points come from weighting those results by the stated rates, and the Phase 4 queue checks them.

<a id="q15"></a>
## Q15. Which cases does the fictional policy send to review?

The study covers only reviewed cases ([H3](discovery/hypotheses.md#h3)), so the policy needs an explicit rule.

**Leaning:** review when the amount is above a set limit, a deadline is within a day of its limit, or a prior refund is found. The limits are invented and stated as such. Requests that cannot be read completely go to the analyst by hand first, as in the [process map](discovery/process-map.md#proposed-process), and enter the study only once complete.
