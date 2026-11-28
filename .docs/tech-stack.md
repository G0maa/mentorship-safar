# Tech Stack

The technologies chosen and, briefly, why. Fill this in as decisions are made, and record the *why* for significant ones as an [ADR](./decisions/).

_Owner: TODO · Last reviewed: TODO_

| Layer | Choice | Notes / rationale |
| --- | --- | --- |
| Backend | TODO | |
| Datastore | TODO | |
| Identity | TODO | |
| Payments | Stripe (test mode) | Safar is merchant of record; manual capture lets us charge only after the supplier confirms. See [pay-for-booking](./use-cases/booking/pay-for-booking/pay-for-booking.md). |
| Flight / hotel inventory | Duffel | One API across many airlines with a free test mode; paid from Safar's Duffel balance. Hotels via Duffel Stays, later. |
| Infra / hosting | TODO | |

<!-- TODO: versions, build tool, CI/CD, environments. -->
