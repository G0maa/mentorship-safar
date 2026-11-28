# Wiki

All Safar documentation lives here. Start with this page.

## Contents

### Requirements
1. [Glossary](./glossary.md): the ubiquitous language, with each term defined once
2. [Actors](./actors/actors.md)
3. [User Journeys](./user-journeys/user-journeys.md)
4. [Use Cases](./use-cases/use-cases.md): the table of contents. Each use case can embed its own flow and state diagrams.

### Design
1. [Architecture](./architecture/architecture.md): C4 context and containers
2. [Tech Stack](./tech-stack.md)
3. [ERD](./domain/erd.md): the data model

### Research
1. [Inventory sources](./research/inventory-sources.md): GDS vs NDC vs aggregators like Duffel, and the options for hotels

### Decisions
1. [Architecture Decision Records](./decisions/): the log of why we chose X
2. [Designs](./designs/): design specs for work that is not a use-case

## Templates

| Template | Use it for |
| --- | --- |
| [`use-cases/_use-case-template.md`](./use-cases/_use-case-template.md) | a new use-case spec |
| [`decisions/_template.md`](./decisions/_template.md) | an architecture decision record |

## Conventions

1. **One folder per use case**, at `use-cases/<area>/<use-case>/`, with the spec named after the folder in kebab-case.
2. **Diagrams go inline as Mermaid** so they diff in pull requests. Binary exports live in the use case's `images/`.
3. **The spec is the source of truth.** When code and spec disagree, fix the spec in the same PR.
4. An `implementation-plan.md` beside a spec is gitignored working notes. Anything worth keeping belongs in the spec.

## Project Management
- Status, ownership and sprints live in GitHub Projects.
- [Mentorship tasks](./mentorship-tasks.md): done and upcoming tasks, with links to PRs and files.

## Notes
1. Structure is subject to change.
