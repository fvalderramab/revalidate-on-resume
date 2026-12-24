# 0013. Publish a technical post first and keep a preprint possible

Status: accepted, 2026-12-23

## Context

A post reaches the intended readers sooner. A preprint needs habits that cannot be added after the results are in.

## Decision

Publish a technical post first. Work from the start as if a short preprint might follow:

- hypotheses, metrics, margins and analysis are preregistered in the repository, in a tagged commit, before the frozen test set is run;
- seeds are fixed for the case generator, the simulator and the order of runs;
- exact model versions and dates are recorded with every run;
- negative results are reported.

## Consequences

- Anything added after preregistration is labeled exploratory.
- This topic moves quickly, so the search for related work is repeated before publishing.
- Nothing claims a new mechanism.
