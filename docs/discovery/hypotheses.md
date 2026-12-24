# Hypotheses

Eight starting assumptions, tested against public sources only. One was dropped as a result. Nobody has been interviewed, so no hypothesis can score higher than "supported by public sources". IDs such as E05 point to the [evidence log](evidence-log.md).

| | Hypothesis | Status |
|---|---|---|
| [H1](#h1) | A merchant refund can land while a reversal is open and pay the consumer twice | **Supported by public sources.** How often is unknown |
| [H2](#h2) | Enough time passes between approval and execution for the case to change | **Unvalidated assumption.** Now a parameter |
| [H3](#h3) | An issuer has a person approve a reversal before money moves | **Mixed.** Scoped to cases the fictional policy sends to review |
| [H4](#h4) | Analysts spend more time collecting and checking information than deciding | **Partly supported**, outside Colombia only |
| [H5](#h5) | Short legal deadlines cause errors at issuers | **Supported by public sources** for deadlines in the US. Unsupported for day counting and for Colombia |
| [H6](#h6) | The issuer's analyst judges the merits of the claim | **Dropped.** Contradicted by the ministry |
| [H7](#h7) | An LLM asked whether anything relevant changed will miss changes | **Mixed** |
| [H8](#h8) | Asking for approval again too often makes people approve without reading | **Unsupported** here. By analogy only |

<a id="h1"></a>
## H1. A merchant refund can land while a reversal is open and pay the consumer twice

- **For:** The decree has an article for exactly this case, art. 2.2.2.51.10 (E01). Colombia's e-commerce chamber asked for a rule to avoid double payouts, and the ministry accepted it (E05). A US bank examiner describes an issuer that finds the merchant refund only after its own credit is final (E17). Visa makes the issuer responsible for checking (E20), and from April 2027 the check must run up to the day of processing (E21). Stripe warns of the same overlap (E22).
- **Against:** No source gives a rate. Under the Colombian text the consumer owes the money back to the merchant, so the issuer may not carry the loss. Visa and Stripe have a commercial interest.
- **What would settle it:** Issuer or acquirer data on reversals where a refund also exists.

<a id="h2"></a>
## H2. Enough time passes between approval and execution for the case to change

- **For:** The participants have 15 business days to complete a reversal (E01), and the consumer regulator puts the whole procedure at about 20 business days (E09). The 2025 draft expects the parties to settle inside that window (E03). A former dispute lead at a European issuer describes cases piling up (E33).
- **Against:** All of these measure the whole procedure. None measures the gap between a person approving and the money moving, and a backlog is time before the decision, not after it. The gap could be minutes.
- **How the project treats it:** as an unvalidated assumption. Pause length and change rate are experiment parameters, and we report the break-even points ([Q14](../open-questions.md#q14)). No result will say that real pauses are long.
- **What would settle it:** Asking analysts what happens after they press "approve". Nothing in the plan waits for that.

<a id="h3"></a>
## H3. An issuer has a person approve a reversal before money moves

- **For:** A US examiner suggests that experienced staff review disputes a second time (E18). Two job postings have the analyst decide the outcome or apply the credit (E16, E26).
- **Against:** Issuers let small amounts through without working the case: under US$25–35 at small US institutions (E25), and at times under €15 at a European bank (E33). In Colombia the issuer's check is about form (E07), which is easier to automate. No source describes an approval step at a Colombian issuer.
- **How the project treats it:** the study covers only cases that the fictional policy sends to human review ([Q15](../open-questions.md#q15)). It says nothing about how many real cases that would be.
- **What would settle it:** The same interviews as H2, asking who approves and above what amount.

<a id="h4"></a>
## H4. Analysts spend more time collecting and checking information than deciding

- **For:** In a study of 23 institutions, intake often lacked data and the back office had to research again or call the customer (E23). One small bank typed in every disputed transaction by hand (E24). A posting centers the job on transaction research and phone calls (E26). A former issuer lead lists pulling data and reviewing evidence before deciding (E33).
- **Against:** Nobody measured the split. All four sources have a commercial interest and are from outside Colombia.
- **What would settle it:** Timing a handful of cases, or asking analysts to walk through their last difficult one.

<a id="h5"></a>
## H5. Short legal deadlines cause errors at issuers

- **For:** Dispute handling, including late investigations, credits and notices, is among the most cited violations at US banks (E18). One large issuer made mistakes on hundreds of thousands of disputes and missed legal time limits (E19). Colombia's ministry was told that the time limits do not fit participants' capacity (E04).
- **Against:** The causes named are training, resources, systems and vendor oversight. No source blames the counting of business days or holidays, which is what a deadline calculator would fix.
- **What would settle it:** Examples of cases that were late because someone counted wrong.

<a id="h6"></a>
## H6. The issuer's analyst judges the merits of the claim (dropped)

- **For:** In card chargebacks the issuer does weigh the merchant's documents, and one Colombian acquirer presents both procedures under one heading (E15).
- **Against:** For the legal reversal, the ministry says the issuer examines the minimum content of the notice and does not assess the grounds (E07). The issuers' association has argued the same since 2016 and adds that banks lack the competence to judge defects (E06, E12).
- **Decision:** dropped. The analyst checks the content of the request, the deadlines and any prior refund. "New evidence" now means new information about those, never proof about the product ([ADR 0002](../adr/0002-six-pause-scenarios.md)). Whether an LLM is needed for this is [Q13](../open-questions.md#q13).

<a id="h7"></a>
## H7. An LLM asked whether anything relevant changed will miss changes

- **For:** One model never looked again and paid the changed order in 30 of 30 runs (E28). In another study, four of five models often went ahead even though a tool could have shown them the change (E29).
- **Against:** When told explicitly that something changed, three of those five models almost always stopped (E29). A careful instruction also brought unsafe payments to 0 of 30 (E28). V2 asks an explicit question, so it may do well.
- **What would settle it:** The experiment. The preregistered hypothesis should allow for either result.

<a id="h8"></a>
## H8. Asking for approval again too often makes people approve without reading

- **For:** Clinicians override 49–96% of drug safety alerts (E32). A cautious agent went back to the user in 15 of 20 harmless cases (E28), so needless requests do happen.
- **Against:** The first source is from another field, and the second measured requests, not how people react to them. No source covers dispute analysts.
- **What would settle it:** The volunteer session in Phase 4, which is small and only descriptive.

## What this means for the project

H1 is solid and is the reason to go on. H2 becomes a parameter, H3 a scope limit, and H6 is gone. The project continues as a [technical study](../adr/0015-technical-study-with-working-system.md) with a working system, not as a product.
