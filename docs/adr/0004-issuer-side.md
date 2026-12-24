# 0004. Put the fictional fintech on the issuer side

Status: accepted, 2026-12-23

## Context

A reversal involves several institutions. Where the fintech sits decides who the analyst is, which systems it controls and what it can check.

## Decision

The fintech issues the payment instrument, a wallet or a card. Under the decree the consumer notifies the issuer (art. 2.2.2.51.6), and the issuer checks for funds and makes the reversal together with the other participants (art. 2.2.2.51.8).

## Consequences

- The issuer's ledger is ours, so writes to it can be conditional. The merchant's funds are at another institution ([ADR 0007](0007-conditional-writes.md)).
- The e-commerce chamber says that in practice other participants execute the reversal ([E08](../discovery/evidence-log.md#e08)). The simulator therefore needs a separate acquirer service that can fail and change independently.
- We found no public description of this analyst at a Colombian issuer. The role is an assumption, limited to cases that the fictional policy sends to review ([Q15](../open-questions.md#q15)).
