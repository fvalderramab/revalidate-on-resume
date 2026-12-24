# 0010. Trace with Langfuse, measure with our own ledger

Status: accepted, 2026-12-23. Limits checked that day.

## Context

Traces help with debugging and demos. The [free cloud tier](https://langfuse.com/pricing) includes 50,000 units a month and 30 days of data access. [Traces, observations and scores each count as a unit](https://langfuse.com/docs/administration/billable-units).

The full experiment is about 5,400 episodes (60 cases, 6 scenarios, 5 strategies, 3 runs). At an assumed ten units each, that is 54,000 units: more than a month's allowance.

## Decision

- Use Langfuse cloud on the free tier, with synthetic data only.
- Keep the instrumentation behind a thin layer of our own, so the tool can be replaced.
- Compute every experiment metric from our ledger and run table, never from Langfuse.

## Consequences

- Full runs trace a sample. A run must complete and be scored with tracing switched off.
- Nothing published may depend on a trace that expires after 30 days.
