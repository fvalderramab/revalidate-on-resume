# 0005. The LLM extracts, code decides, a person approves

Status: accepted, 2026-12-23. The LLM's place in step 1 depends on Q13

## Context

The case arrives as free text and attachments, but the rules are explicit: dates, a list of grounds, an amount, a list of objections. Money moves at the end.

## Decision

1. The LLM extracts facts, each with a citation to the text it came from. It has no write tools, and it treats the documents as data, never as instructions.
2. Deterministic, versioned code applies the policy and builds the proposal.
3. A person approves, edits or rejects it, after checking the request's content, the deadlines and any prior refund. Nobody judges the merits.
4. Deterministic code executes. It accepts only an approval that is unexpired, unused, and whose digest matches the exact action.

## Consequences

- V2 is the only strategy where an LLM takes part in the decision to go ahead.
- Binding the approval to the exact action is required, not optional. Swapping the action after approval has been [reproduced in one LangGraph Agent Server setup](https://arxiv.org/abs/2609.21081).
- The LLM must earn its place. Phase 1 compares it with a structured form plus rules on free-text requests, and [Q13](../open-questions.md#q13) says what result would remove it.
