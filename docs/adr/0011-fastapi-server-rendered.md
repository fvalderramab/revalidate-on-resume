# 0011. FastAPI with server-rendered pages

Status: accepted, 2026-12-23

## Context

The analyst needs a queue and an approval page. A separate frontend would add a second codebase to a project with 8–10 hours a week.

## Decision

FastAPI with [server-rendered templates](https://fastapi.tiangolo.com/advanced/templates/). No separate frontend app.

## Consequences

- The approval page is rendered from the same stored record whose digest is checked before executing. What the analyst sees is what runs.
- When approval is asked again, the page shows what changed since the last one.
- Pages stay simple. Login, roles and four-eyes approval are documented in Phase 5, not built.
