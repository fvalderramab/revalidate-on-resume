# 0006. Use LangGraph for the workflow, and only for the workflow

Status: accepted, 2026-12-23. Version checked that day: [1.3.6](https://pypi.org/project/langgraph/1.3.6/), which needs Python 3.11 or later.

## Context

A case follows a short, fixed path: extract, apply the policy, propose, wait for a person, revalidate, execute, confirm. It pauses once.

**The honest answer: a queue plus a state machine in a database table would be enough.** Nothing in this flow needs an agent framework.

## Decision

Use LangGraph for the workflow, with an exact version pinned. Keep the policy, the five strategies and the executor as plain Python that never imports it.

Why use it at all:

- It provides checkpoints, pause and resume, and replay for debugging. Writing that alone, at 8–10 hours a week, would take time from the experiment.
- The question is about approvals inside agent workflows. Testing it in a framework that people building agents are likely to know (our assumption) makes the result easier to use.

What it does not provide:

- **Exactly-once effects.** On resume, [the node runs again from the start](https://docs.langchain.com/oss/python/langgraph/interrupts). Retries give [at-least-once execution](https://docs.langchain.com/oss/python/langgraph/fault-tolerance). Idempotency is our job.
- **Freshness.** Its documentation advises [re-reading external state after a long interrupt](https://docs.langchain.com/oss/python/langgraph/interrupts). Doing so is also our job, and it is the subject of this project.

## Consequences

- Phase 2 must run the same strategies on a minimal state machine without LangGraph. If that is simpler and just as reliable, the write-up says so.
- The approval node does nothing before the interrupt except read state.
- A node that a paused case is about to enter [must not be renamed or removed](https://docs.langchain.com/oss/python/langgraph/graph-api), so changing the graph needs a migration test.
- The API moves fast: [seven releases between 8 and 22 December 2026](https://github.com/langchain-ai/langgraph/releases). Upgrades are deliberate and rerun the tests.
- **When to reverse this:** if duplicate effects remain in the kill-and-resume test and the framework is the cause.
