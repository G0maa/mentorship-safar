# 0003 — Safar is merchant of record, charging through Stripe

- **Status:** Accepted
- **Date:** 2026-11-28
- **Deciders:** Mohammed Gomaa

## Context
With Duffel as the supplier ([0002](./0002-book-flights-through-duffel.md)), Duffel charges Safar, not the traveller. Safar can either let Duffel collect the traveller's card (Duffel Payments: Duffel's component takes the card and runs 3-D Secure, and Safar records the result), or charge the traveller itself through its own payment gateway and pay Duffel from its balance. Designing payment handling (authorization, capture, void, webhooks, reconciliation) is one of the things this project is meant to exercise.

## Decision
Safar is the merchant of record. It charges the traveller through Stripe, in test mode, using PaymentIntents with manual capture: the card is authorized before booking with Duffel and captured only after Duffel confirms the order, or voided if it doesn't. The flow is specified in [pay-for-booking](../use-cases/booking/pay-for-booking/pay-for-booking.md).

## Consequences
- Safar owns the payment state machine, signed-webhook handling, idempotency and the failure cases between Stripe and Duffel, which is more to build than Duffel Payments.
- The traveller is never charged for a booking the supplier rejected.
- Safar carries the opposite risk: having paid Duffel from its balance without collecting from the traveller, if capture fails after the order is created. The flow checks the authorization is capturable before booking, cancels the order when the refund to the balance is full, and hands every other case to the System Admin.
- Card data stays inside Stripe Elements, so Safar handles only Stripe IDs.
- Refunds on cancellation become Safar's job too, in a later use-case.
