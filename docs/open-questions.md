# Open questions

What Phase 1 has to settle before code depends on it. Each question has a leaning, not a decision. IDs such as E07 point to the [evidence log](discovery/evidence-log.md).

| | Question | Needed by |
|---|---|---|
| [Q1](#q1) | What counts as a change outside the recorded dependencies? | Phase 1 |
| [Q2](#q2) | When does V4 ask for approval again? | Phase 1 |
| [Q3](#q3) | Is paying after a merchant refund "wrong"? | Phase 1 |
| [Q4](#q4) | What does a passed deadline change? | Phase 1 |
| [Q5](#q5) | Which policy version governs an open case? | Phase 1 |
| [Q6](#q6) | Which new evidence can change an issuer's decision? | Phase 1 |
| [Q7](#q7) | How many base cases, and what margin for V4 against V3? | Phase 1 |
| [Q8](#q8) | Who checks the merchant's funds, and when? | Phase 1 |
| [Q9](#q9) | Is thinking mode on or off for extraction? | Phase 2 |
| [Q10](#q10) | Is Saturday a business day? | Phase 1 |
| [Q11](#q11) | Are case narratives written in Spanish? | Phase 1 |
| [Q12](#q12) | Has the 2025 draft been issued, and what happens to the fraud ground? | Before Phase 1 |

<a id="q1"></a>
## Q1. What counts as a change outside the recorded dependencies?

If V3 finds a change because the pipeline reads that data, automatic tracking would have recorded it for V4 too. Hiding a source from V4 by hand would rig the test. Three definitions avoid that:

| Definition | Example | V3 | V4 | V5 |
|---|---|---|---|---|
| **A. A new record appears.** The pipeline searched, found nothing and had no version to record | It looked for refunds and found none; one appears later | Finds it | Misses it, unless the search itself was recorded | Finds it if the probe covers that source |
| **B. The version does not move.** The source changes but reports the same version | A merchant API that never updates its version number | Finds it by reading again | Misses it | Finds it only if the probe compares content |
| **C. Nobody reads the source** | A settlement notice arrives in an unconnected mailbox | Misses it | Misses it | Finds it only if the probe covers it |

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

The decree lists three objections, and a prior refund is not among them. Article 2.2.2.51.10 makes the consumer return the money to the merchant ([both texts](discovery/process-map.md#current-process-as-documented)). So the issuer may be following the rules in force while the consumer is paid twice. The 2025 draft would make proof of a refund an objection the merchant can raise.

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
## Q6. Which new evidence can change an issuer's decision?

The issuer does not assess the merits (E07), so another photo of the broken product should not matter. A corrected amount, a missing proof of complaint, a withdrawal or a settlement should.

**Leaning:** build the scenario from the second group and from irrelevant additions, half and half, so that it tests both missed changes and needless re-approvals.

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

Nothing found up to 23 December 2026 suggests it was, but the last official list we could read stops at 12 November. **A person needs to check the [Presidency's list of decrees](https://dapre.presidencia.gov.co/normativa/decretos-2026)**, which sits behind a CAPTCHA.

If it is issued, fraud would leave the 15-day procedure, and the first version would lose one of its three grounds. The "policy changes" scenario would also stop being hypothetical.
