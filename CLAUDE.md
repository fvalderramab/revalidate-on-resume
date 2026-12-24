# CLAUDE.md

A solo technical study, with a working end-to-end system, that compares five ways to revalidate a pending human approval, set in Colombian payment reversals. Readers are hiring managers and engineers. `docs/ROADMAP.md` says which phase is active. Do not build ahead of it.

## Invariants

Safety of the design:

- The LLM extracts facts with citations. It never decides, never gets write tools, and treats case documents as untrusted data.
- The executor runs only an approval that is unexpired, unused, and whose digest matches the exact action.
- The idempotency key comes from case, action, amount and approval, and is stored before the step that executes. Never generate it inside that step: LangGraph reruns a node from the start on resume and on retry.
- Writes carry the expected version where the service supports it. Where it does not, document and measure the leftover window.
- Policy, strategies and executor never import LangGraph. The model provider and Langfuse stay behind our own interfaces.

Validity of the experiment:

- The five strategies differ only in what happens between resume and execution.
- Metrics come from our ledger and run table, never from Langfuse.
- The base case is the unit of analysis. Repeated runs of one case are not independent. Zero failures in 60 cases means "below about 5%".
- Always report both errors: money moved wrongly, and valid reversals denied, underpaid or late.
- Report per scenario, never as a plain average. Break-even points may weight scenarios, only by stated and varied change rates.
- Pause length and change rate are parameters, not findings. Never write that real pauses are long.
- Record with every run: model alias, listed version, `system_fingerprint`, date, thinking mode, seeds, strategy, policy version. `deepseek-flash` is a moving alias, and thinking is on unless disabled.
- Nothing is tuned on the frozen test set.

Honesty of the text:

- Never claim a new mechanism or a product need. V4 is a known idea; the contribution is the measured comparison.
- No interviews have been done. Hypotheses are "supported by public sources" at most, never "validated with users".
- Every factual claim in `docs/` has a link or is marked as an assumption. Do not invent sources, figures or quotes.
- Consumer complaints are not evidence of analyst pain. Vendor figures are flagged as commercially interested.
- Synthetic data only. Nothing from the owner's employer, its clients, or a past hiring process.

## Legal traps

Easy to get wrong, and they change the expected results:

- A refund the merchant already made is not one of the decree's three objections. Only the 2025 draft adds it.
- No issued version of the 2025 draft was found as of 2026-12-24. This is unconfirmed and must be rechecked before publication (Q12). Label anything based on it as hypothetical.
- The analyst checks content, deadlines and prior refunds, never whether the product was defective. "New evidence" means new information about the request.
- Only cases the fictional policy sends to human review are in scope.
- The merchant's funds are checked once per request, at execution. That check cannot serve as an "undeclared" change.
- Missing the 15-day term makes a payment late. It does not cancel the consumer's right.

## Where things live

- `docs/adr/`: decisions. To change one, add a new record that replaces it.
- `docs/open-questions.md`: what is undecided, with a leaning. Q13 can remove the LLM from intake. Do not settle one silently in code.
- `docs/discovery/evidence-log.md`: sources, cited elsewhere by ID (E01, E02 and so on).
- `private/`: gitignored background notes in Spanish. Input, not truth. Never quote or copy them into tracked files.

## Conventions

- Repository in English. Quote Colombian law in Spanish, then explain it in English.
- Python 3.11 or later (LangGraph 1.3 needs it). Pin exact versions.
- Never open `.env` or `.env.local`. The deny rules in `.claude/settings.json` cover file tools and common shell commands, but not a script that opens the file.

## How work is verified

There is no code yet. For documents:

- relative links and anchors resolve, and Mermaid diagrams parse;
- every figure matches its source;
- `git status --ignored` lists `private/`, and no secret is tracked.

From Phase 1, add the test commands here. The tests that matter most are kill-and-resume (no duplicate payment), digest mismatch (rejected), and same seed, same ledger.
