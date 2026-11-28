# mentorship-safar

Safar (سفر, "travel" in Arabic and Farsi) is a flight and hotel search-and-booking backend in the style of Skyscanner and Booking.com, built for the Java mentorship. Travellers search for flights and stays, compare offers and book them.

**Stack:** not chosen yet. It will follow [mentorship-restaurant](https://github.com/G0maa/mentorship-restaurant) unless an ADR says otherwise. Record each choice in `.docs/tech-stack.md`, and the significant ones as an ADR.

## Commands

None yet. Add the build, test and run commands here when the project is scaffolded.

## Documentation

All project docs live under `.docs/`. Start at `.docs/wiki.md`. Do not use a top-level `docs/`, even where tooling defaults to it.

- **Use-cases** live in `.docs/use-cases/<area>/<use-case>/<use-case>.md`, copied from `.docs/use-cases/_use-case-template.md`, with diagrams inline as Mermaid. List each one in `.docs/use-cases/use-cases.md`. **The spec is the source of truth: when code and spec disagree, fix the spec in the same PR.**
- **Work that is not a use-case** (refactors, test infrastructure, cross-cutting changes) gets a design spec, `.docs/designs/YYYY-MM-DD-<topic>-design.md`, committed with the work. A design records scope, decisions and what is deliberately left out. Once the work is implemented, the code and its tests take over, so update a design only while its work is in flight.
- **Decisions** are ADRs in `.docs/decisions/`, numbered and append-only. Copy them from `_template.md` and list them in the README there.
- **Implementation plans are gitignored** (`.docs/use-cases/**/implementation-plan.md`, `.docs/designs/*-plan.md`). They are working notes, so anything worth keeping belongs in the spec or design.
- **Terms** mean what `.docs/glossary.md` says. Add a term there before using it in a spec.

## Conventions

- Branches: `feat/GH-<issue>-<slug>`. Issues are tracked as GitHub sub-issues under an umbrella issue.
- Commit messages explain *why*, not just what.
- Do not add dependencies without a written reason.
