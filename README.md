# Safar

Safar (سفر, "travel" in Arabic and Farsi) is a flight and hotel search-and-booking backend in the style of Skyscanner and Booking.com, built for the Java mentorship. Travellers search for flights and stays, compare offers and book them.

## Documentation

All project documentation lives under [`.docs`](./.docs). Start at the
[**wiki**](./.docs/wiki.md): it is the entry point and links everything else.

- [Glossary](./.docs/glossary.md) · [Actors](./.docs/actors/actors.md) · [User Journeys](./.docs/user-journeys/user-journeys.md)
- [Use Cases](./.docs/use-cases/use-cases.md): one folder per use case; [`pay-for-booking`](./.docs/use-cases/booking/pay-for-booking/pay-for-booking.md) is the reference shape
- [Architecture](./.docs/architecture/architecture.md) · [ERD](./.docs/domain/erd.md) · [Tech Stack](./.docs/tech-stack.md)
- [Architecture Decision Records](./.docs/decisions/) · [Inventory sources](./.docs/research/inventory-sources.md): GDS vs NDC vs Duffel
- [Mentorship tasks](./.docs/mentorship-tasks.md): done and upcoming tasks, tracked under the umbrella issue [#3](https://github.com/G0maa/mentorship-safar/issues/3)

New spec or decision? Copy the matching skeleton from the
[templates table](./.docs/wiki.md#templates) rather than starting from scratch.

## Stack

The backend stack is not chosen yet; it will follow [mentorship-restaurant](https://github.com/G0maa/mentorship-restaurant) unless an ADR says otherwise. Decided so far:

- [Duffel](https://duffel.com/docs) for flight inventory and booking ([ADR 0002](./.docs/decisions/0002-book-flights-through-duffel.md))
- [Stripe](https://docs.stripe.com/payments/payment-intents) for charging travellers, with Safar as merchant of record ([ADR 0003](./.docs/decisions/0003-safar-is-merchant-of-record-with-stripe.md))

Both run in test mode.

## Running

Nothing to run yet. Build, test and run commands will be added here when the project is scaffolded.
