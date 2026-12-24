# 0005. The LLM extracts, code decides, a person approves

Status: accepted, 2026-12-23

## Context

The case arrives as free text and attachments, but the rules are explicit: dates, a list of grounds, an amount, a list of objections. Money moves at the end.

## Decision

1. The LLM extracts facts, each with a citation to the text it came from. It has no write tools, and it treats the documents as data, never as instructions.
2. Deterministic, versioned code applies the policy and builds the proposal.
3. A person approves, edits or rejects it.
4. Deterministic code executes. It accepts only an approval that is unexpired, unused, and whose digest matches the exact action.

## Consequences

- V2 is the only strategy where an LLM takes part in the decision to go ahead.
- Binding the approval to the exact action is required, not optional. Swapping the action after approval has been [reproduced in one LangGraph Agent Server setup](https://arxiv.org/abs/2609.21081).
- The LLM is only worth having if extraction is hard. If a form or simple rules capture the same fields, Phase 1 drops the claim and keeps the revalidation study.
