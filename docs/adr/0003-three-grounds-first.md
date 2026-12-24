# 0003. Start with three legal grounds

Status: accepted, 2026-12-23

## Context

The [decree](https://www.mincit.gov.co/mincit_files/mincit/7f/7fd12b9a-7f0d-4171-9966-32fa7a167c49.pdf) lists five grounds for a reversal (art. 2.2.2.51.2). Covering all of them would add work without testing anything new about revalidation.

## Decision

The first version covers fraud, product not received, and defective product.

## Consequences

- The issuer does not judge the merits ([E07](../discovery/evidence-log.md#e07)). What differs between grounds is mostly the date that starts the 5-day window: learning of the fraud, the date the product was due, or the date it arrived defective (art. 2.2.2.51.4).
- "Operation not requested" and "product not as ordered" wait for a later version. So do recurring payments, which have their own rules (art. 2.2.2.51.11).
- The [2025 draft](https://www.mincit.gov.co/mincit_files/mincit/cb/cbd12471-d6e5-4140-acf3-64798e745578.pdf) would send fraud to separate fraud procedures. If it is issued, this decision needs another look ([Q12](../open-questions.md#q12)).
