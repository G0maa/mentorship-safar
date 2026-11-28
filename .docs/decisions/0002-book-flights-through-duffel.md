# 0002 — Book flights through Duffel

- **Status:** Accepted
- **Date:** 2026-11-28
- **Deciders:** Mohammed Gomaa

## Context
Safar needs real flight inventory to search, price and book, with the edge cases that come with it: offers that expire, prices that change, airlines that reject a booking. The options were integrating airlines directly (NDC), going through a GDS such as Amadeus or Sabre, a flight aggregator API, or a seeded dataset. Direct and GDS integrations need commercial agreements and certification. A seeded dataset is free but never fails the way a real supplier does. The options are compared in [inventory sources](../research/inventory-sources.md).

## Decision
Safar books flights through Duffel's flights API, in test mode while the project is a mentorship exercise. Orders are paid from Safar's prepaid Duffel balance (`balance` payment type). How hotels are sourced is left to the hotels use-case: Duffel Stays would work the same way, but an own extranet for property owners is also on the table.

## Consequences
- One API and one set of IDs (`off_`, `ord_`, `pas_`) across many airlines, with offer expiry and price changes to design for.
- Safar depends on one supplier; a supplier abstraction is not built until a second one is needed.
- Safar must keep its Duffel balance funded in the offer's currency, and handle an insufficient balance as a booking failure.
- How the traveller pays is a separate decision: [0003](./0003-safar-is-merchant-of-record-with-stripe.md).
