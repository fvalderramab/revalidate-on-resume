# 0009. SQLite first, Postgres later

Status: accepted, 2026-12-23

## Context

The proof of concept is one process run by one person. LangGraph has [checkpointers for both SQLite and Postgres](https://docs.langchain.com/oss/python/langgraph/checkpointers). SQLite allows [many readers but one writer at a time](https://www.sqlite.org/whentouse.html).

## Decision

SQLite for the proof of concept. Postgres by Phase 5 at the latest, or in Phase 3 if the approval pages and a background worker need to write at the same time.

## Consequences

- SQL lives in one module, and the kill-and-resume test must pass on both databases.
- LangGraph's checkpoints and our ledger are separate writes. A crash between them repeats the step, so idempotency keys are needed with either database.
