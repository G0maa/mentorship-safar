# 0001 — Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-11-28
- **Deciders:** TODO

## Context
We need a lightweight, durable way to record *why* significant technical and product decisions were made. Without one, future contributors re-argue settled questions or lose the rationale.

## Decision
We will keep Architecture Decision Records as numbered Markdown files in `.docs/decisions/`, in the format described by Michael Nygard. Records are append-only: to reverse a decision, add a new ADR that supersedes the old one rather than editing history.

## Consequences
- The rationale lives next to the code and shows up in PR diffs.
- It takes a little ongoing discipline: one short file per significant decision.
