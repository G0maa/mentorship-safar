# Glossary

The shared "ubiquitous language." When a term appears in code, issues or these docs, it means what it says here. One definition per term.

_Owner: TODO · Last reviewed: TODO_

<!-- Draft definitions. Confirm or replace them as the domain is agreed. -->

| Term | Definition |
| --- | --- |
| Search | A traveller's query: origin and destination or location, dates and party size. It returns offers and commits to nothing. |
| Offer | A priced, bookable option returned by a search: a flight itinerary at a fare, or a room at a rate. It may expire or change price before booking. |
| Booking | A committed reservation created from an offer, with a lifecycle of its own (see the state machine in [pay-for-booking](./use-cases/booking/pay-for-booking/pay-for-booking.md#state-machines)). |
| Property | A place to stay listed on the platform, such as a hotel or an apartment, with rooms and rates. |
| Itinerary | The flights that make up one trip: one or more segments, one way or return. |
| Supplier | The external system Safar books inventory through. For flights this is Duffel. |
| Supplier order | The booking as the supplier records it (a Duffel order), with the airline's booking reference. A confirmed booking has exactly one. |
| Payment | The traveller's payment for one booking, held at the payment gateway (a Stripe PaymentIntent), with a lifecycle of its own. |
| Authorization | Reserving the traveller's money on their card without taking it. Can later be captured or voided. |
| Capture | Taking money that was authorized. The traveller is charged only on capture. |
| Void | Releasing an authorization before capture, so the traveller is never charged. |
| Refund | Returning money after capture. |
| Duffel balance | Safar's prepaid account with Duffel, from which supplier orders are paid. |
| Merchant of record | The party that charges the traveller and appears on their card statement. For Safar bookings, Safar. |
| Payment window | The time a booking may stay unpaid before it expires; it ends at the offer's expiry. |
| <!-- TODO --> | |
