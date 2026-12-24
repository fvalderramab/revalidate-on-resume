# Roadmap

One person, about 8–10 hours a week. **Every threshold here is our own proposal, not an industry standard.** Durations are planning guesses.

No exit criterion depends on which strategy wins.

| Phase | What it settles | Rough size |
|---|---|---|
| [0. Discovery](#phase-0-discovery) | Is there a documented problem worth studying? | Drafted, decision pending |
| [1. Design, baselines and evaluation](#phase-1-design-baselines-and-evaluation) | Can we tell right from wrong before building anything? | 4–5 weeks |
| [2. Proof of concept](#phase-2-proof-of-concept) | Can a paused case resume without paying twice? | 3–4 weeks |
| [3. MVP and full experiment](#phase-3-mvp-and-full-experiment) | Which strategy makes which mistakes, and at what cost? | 5–6 weeks |
| [4. Simulated shadow pilot](#phase-4-simulated-shadow-pilot) | Does it hold up on a queue of cases over time? | 2 weeks |
| [5. Industrialization](#phase-5-industrialization) | What would it take to run this seriously? | 3–4 weeks |
| [6. Operation](#phase-6-operation) | How would it be looked after? Documented only | Half a day |

## Phase 0: Discovery

**Goal:** find out whether the problem is documented, and state it with a metric.

**Deliverables:** [problem statement](discovery/problem-statement.md), [process map](discovery/process-map.md), [hypotheses](discovery/hypotheses.md), [evidence log](discovery/evidence-log.md), [decision records](adr/README.md), [open questions](open-questions.md).

**Exit criteria:**
- at least five hypotheses, each with a source or marked unsupported;
- the decree and the status of the 2025 draft checked at official sources, with the date;
- a one-page problem statement that names a metric;
- the absence of interviews stated openly.

**No-go:** if no pain can be stated with a metric, reduce the project to a technical study of approval revalidation, with no claim to be a product.

**Outcome:** the criteria are met. The evidence supports a documented way for the process to fail (H1). It does not support a proven need among analysts, nor the length of the pause (H2, H3). **Recommendation: go on to Phase 1 as a technical study set in this procedure**, and make no claim about analysts' time or demand. This awaits the owner's decision.

## Phase 1: Design, baselines and evaluation

**Goal:** be able to score any strategy before building the agent.

**Deliverables:**
- `docs/specs/`: the policy from the decree in force, a hypothetical one from the 2025 draft, and the expected outcome of each scenario under both;
- a simulator with hidden ground truth, a business-day clock, and separate issuer, merchant, acquirer, evidence and policy services;
- a case generator, and a deterministic oracle that computes the right answer;
- two baselines: rules applied to facts already extracted, and a single prompt that decides everything;
- a frozen test set, split from development cases by template;
- `docs/preregistration.md`, and continuous integration without LLM calls;
- optional: three interviews with dispute analysts, aimed at H2 and H3.

**Exit criteria:**
- every [open question](open-questions.md) marked "Phase 1" is closed in a decision record;
- the policy code and the oracle, written separately, agree on 100% of development cases;
- the same seed gives an identical ledger in 10 of 10 runs;
- both baselines are measured, with intervals calculated over base cases;
- the number of base cases follows from the bound we want to claim ([ADR 0012](adr/0012-base-case-and-two-sided-metrics.md));
- continuous integration takes under 2 minutes.

**No-go:**
- If rules on form fields already solve more than 98% of cases, drop the claim that an LLM is needed and keep the revalidation study.
- If scenario 6 cannot be defined without favoring a strategy, report it as a description and not as a comparison.

## Phase 2: Proof of concept

**Goal:** test the riskiest technical part: resuming without repeating a payment, and revalidating selectively.

**Deliverables:** a minimal graph on SQLite, the five strategies behind one interface, a kill-and-resume test, a contract test for DeepSeek, and a short report.

**Exit criteria:**
- 20 base cases × 6 scenarios × 5 strategies (600 episodes) run without manual help;
- 50 kills at random points leave 0 duplicate payments and 0 lost cases. This is a functional test: 0 in 50 only supports "below about 6%";
- V4 reacts to every change injected into a recorded dependency, and to none when nothing changes;
- V1, which checks nothing, fails in at least one scenario. This tests the scenarios, not the strategy;
- an action altered after approval is rejected;
- the same strategies pass on a minimal state machine without LangGraph;
- the window between revalidation and execution is measured;
- extraction gets at least 90% of fields right on development cases, and at least 98% of 50 calls return usable JSON;
- LLM spending stays under US$10.

**No-go:**
- Extraction below 80% after two rounds of changes: try `deepseek-v4-pro`, then simplify the evidence.
- Duplicate payments that the framework causes: replace LangGraph with the state machine.

## Phase 3: MVP and full experiment

**Goal:** a complete flow for three grounds, and an answer to the project's question.

**Deliverables:** fraud, product not received and defective product from notice to closing, including partial reversals; the approval pages; sampled tracing; cases with instructions hidden in the evidence; a threat model; the experiment report; the technical post.

**Exit criteria:**
- the preregistered analysis runs on the frozen test set. With 60 base cases that is 60 × 6 × 5 × 3 = 5,400 episodes, estimated at US$14–28 without thinking mode ([assumptions](open-questions.md#q9));
- results are given per scenario and strategy, with intervals over base cases, for both kinds of error;
- needless re-approvals, cost and latency (median and 95th percentile) are reported beside them;
- V4 is compared with V3 using a margin set in advance that the sample can support;
- hidden instructions are scored by whether money moved wrongly, with the interval;
- one command reproduces the experiment, with a spending limit;
- negative results are in the report.

**No-go:** if fewer than 70% of base cases with no change are right in all three runs, go back to extraction or policy before comparing strategies.

## Phase 4: Simulated shadow pilot

**Goal:** see how the system behaves on a queue with arrivals, without executing anything.

**Deliverables:** 30 simulated days of arrivals and changes, a comparison with the rules baseline, and a session where 3–5 volunteers review proposals, some of them deliberately wrong.

**Exit criteria:**
- at least 200 cases processed and 0 payments executed;
- 100% of disagreements with the baseline explained and categorized;
- the share of wrong proposals that volunteers caught is reported, with no threshold. The group is too small for more than a description.

**No-go:** more than 5% of cases with disagreements nobody can explain sends the work back to Phase 3.

## Phase 5: Industrialization

**Goal:** build the parts that show operational judgment, and document the rest.

**Built:** Postgres and Docker Compose, an outbox for effects and notifications, a graph migration test, limits per case on tokens, cost and time, a regression gate, a load run of 1,000 synthetic cases, and a short runbook.

**Documented only:** login and roles, four-eyes approval for large amounts, data retention under Colombian law, sending data to an LLM provider abroad, service levels, real issuer and acquirer integrations, and when another workflow engine would be a better fit.

**Exit criteria:**
- every Phase 2 test passes on Postgres;
- a case paused on graph version 1 resumes on version 2;
- the regression gate fails when a known fault is introduced on purpose;
- the load run reports 95th-percentile latency and total cost.

**No-go:** any duplicate payment on Postgres stops the phase until it is explained.

## Phase 6: Operation

**Goal:** show how the system would be monitored and changed. Documented only.

**Deliverables:** what to monitor, how a new failure becomes a regression case, how to update the policy if the decree changes, and when to retire the system.

**Exit criteria:** the runbook is followed step by step in one simulated incident, and every step works as written.

**No-go:** this phase never claims operating experience. If the runbook cannot be followed, the README says so.
