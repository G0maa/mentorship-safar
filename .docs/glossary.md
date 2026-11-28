# Glossary

The shared "ubiquitous language." When a term appears in code, issues or these docs, it means what it says here. One definition per term.

_Owner: TODO · Last reviewed: TODO_

<!-- Draft definitions. Confirm or replace them as the domain is agreed. -->

| Term | Definition |
| --- | --- |
| Search | A traveller's query: origin and destination or location, dates and party size. It returns offers and commits to nothing. |
| Offer | A priced, bookable option returned by a search: a flight itinerary at a fare, or a room at a rate. It may expire or change price before booking. |
| Booking | A committed reservation created from an offer, with a lifecycle of its own (TODO: `domain/state-machines.md`). |
| Property | A place to stay listed on the platform, such as a hotel or an apartment, with rooms and rates. |
| Itinerary | The flights that make up one trip: one or more segments, one way or return. |
| <!-- TODO --> | |
