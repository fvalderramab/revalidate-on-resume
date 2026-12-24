# Process map

One reversal request under art. 51 of Ley 1480 and Decreto 587 de 2016, seen from the issuer. IDs point to the [evidence log](evidence-log.md). Unless another source is given, legal steps come from the decree (E01).

## Who is involved

| Actor | Role in the procedure |
|---|---|
| Consumer | Complains to the merchant and notifies the issuer, both within 5 business days |
| Merchant | Issues proof of the complaint. May refund the consumer directly |
| Issuer | Receives the notice, checks its minimum content, and reverses the payment together with the other participants |
| Acquirer or gateway | Connects the merchant to the payment system. In practice another participant may execute the reversal instead of the issuer (E08). One gateway places it between issuer and acquirer (E34) |
| Analyst | Works for the issuer. The decree does not mention this role, and no public source describes it for Colombia |

## Current process, as documented

```mermaid
sequenceDiagram
    actor C as Consumer
    participant M as Merchant
    participant I as Issuer
    actor A as Analyst
    participant G as Acquirer or gateway
    C->>M: Complaint with ground and amount
    M-->>C: Proof of complaint
    C->>I: Notice with six minimum items
    Note over C,I: Both within the same 5 business days
    I->>A: Request to check
    A->>I: Complete, on time, amount confirmed
    I->>G: Reverse the payment
    Note over I,G: Merchant funds are checked once per request
    alt Merchant has enough funds
        G-->>I: Full amount
    else Not enough funds
        G-->>I: Partial amount
        M-->>C: Pays the rest directly
    end
    I-->>C: Credits the money and reports the result
    Note over C,G: 15 business days from the notice
```

The analyst's steps are our assumption. The rest follows the decree.

**The six minimum items of the notice** (art. 2.2.2.51.7): reasons, ground, amount, transaction, account or card charged, and proof of the complaint to the merchant.

**The three objections** (art. 2.2.2.51.8):

> "En contra de la solicitud de reversión del pago será oponible la inexistencia de la operación, la inexistencia de fondos, y la omisión de informar la causal alegada y que sustenta la solicitud de la reversión."

In English: a request can be opposed because the transaction does not exist, because there are no funds, or because the consumer did not state the ground. The decree does not say who raises these objections; the 2025 draft gives them to the merchant (E03). **A refund the merchant already made is not on the list.** The decree deals with it elsewhere (art. 2.2.2.51.10):

> "En caso de que proceda la reversión del pago por parte del emisor del instrumento de pago y el proveedor haya realizado directamente la devolución del precio pagado, el consumidor será responsable de devolver los recursos directamente al proveedor."

In English: if the issuer reverses the payment and the merchant had also refunded it directly, the consumer must return the money to the merchant.

### Legal reversals and card chargebacks

These are two procedures that can cover the same purchase. The reversal is a legal right, and the issuer does not weigh evidence on the merits (E07). The chargeback follows card-network rules, where the issuer does review the merchant's documents (E15). One acquirer presents them under a single heading (E15), while a gateway's contract keeps them apart (E34). This project models only the legal reversal.

### What can change while a request is open

| Change | Documented where |
|---|---|
| The merchant refunds directly | The decree (E01), the e-commerce chamber (E05), a US examiner (E17) |
| The parties settle | The 2025 draft, which would end the procedure when they do (E03) |
| The consumer adds or corrects information | The issuers' association, which asks how to treat it (E06) |
| The merchant's funds run out | The decree, which then orders a partial reversal (E01) |
| The rules change | The 2025 draft, which has no rule for requests already open (E03) |

## Proposed process

This is a design, not something that exists. The language model only extracts. Code applies the policy and executes, and a person approves. Whether the first step needs an LLM at all is [open](../open-questions.md#q13).

```mermaid
flowchart TD
    N["Notice and attachments arrive"] --> X["LLM extracts facts with citations"]
    X --> V{"Code: complete and supported by the text?"}
    V -- No --> H["Analyst handles the case by hand"]
    V -- Yes --> P["Code applies a dated policy version and looks for prior refunds"]
    P --> Q{"Does the fictional policy require review?"}
    Q -- No --> O["Outside this study"]
    Q -- Yes --> F["Code freezes the proposal and records what it depended on"]
    F --> W["Analyst approves, edits or rejects"]
    W -- Rejects --> Z["Close and notify"]
    W -- Edits --> P
    W -- Approves --> R{"Revalidate with V1, V2, V3, V4 or V5"}
    R -- Needs a new approval --> P
    R -- Still valid --> E["Code executes once"]
    E --> L["Code confirms the effect in the ledger"]
    L --> Z
```

| Step | Who does it now (assumed) | Who would do it |
|---|---|---|
| Read the notice and find dates, ground, amount and transaction | Analyst | LLM, with a citation for each fact, or a form plus rules if the LLM does not earn its place |
| Check content, deadlines and prior refunds | Analyst | Code, with a versioned policy. The analyst reviews the result |
| Decide | Analyst | Analyst, on a prepared proposal |
| Notice that the case changed after the decision | Nobody, or by chance | One of the five strategies being compared |
| Move the money | Issuer and other participants | Code, once per approval |

**The pause** runs from freezing the proposal to executing it. This is where the experiment changes the world. Its real length is unknown, so it is a parameter ([Q14](../open-questions.md#q14)).

**The window that remains** runs from the end of revalidation to the write. Inside the issuer's own ledger, a conditional write can close it. When the money moves at another institution, it stays open, so it has to be documented and measured ([ADR 0007](../adr/0007-conditional-writes.md)).
