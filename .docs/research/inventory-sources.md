# Inventory sources: where flights and stays come from

Background for [ADR 0002](../decisions/0002-book-flights-through-duffel.md): the ways a booking site can get bookable flights and hotel rooms, and what each costs to use.

_Owner: TODO · Last reviewed: 2026-11-28_

## Flights

| Source | What it is | Examples | What it takes | Trade-offs |
| --- | --- | --- | --- | --- |
| **GDS** (Global Distribution System) | Large networks, dating from the 1960s–70s, that pool schedules and fares from hundreds of airlines. Traditional travel agencies book through them. | Amadeus, Sabre, Travelport | Commercial contract, certification, and usually IATA accreditation to issue tickets. Legacy message formats, with modern APIs layered on top. | Widest airline coverage in one connection. Slow and costly to get access to; content is often less rich than the airline's own (bundles, seats, extras). Many low-cost carriers are missing or partial. |
| **NDC** (New Distribution Capability) | An IATA standard that lets an airline sell through its **own** API, bypassing the GDS. | Airline NDC APIs (e.g. Lufthansa Group, British Airways, American Airlines) | One integration and one commercial agreement **per airline**, plus ticketing accreditation. | Richest content and sometimes better fares. Coverage grows one airline at a time, and each airline's implementation differs. |
| **Direct / low-cost carrier connectivity** | Proprietary APIs of individual airlines, typically low-cost carriers that never joined the GDS model. | Varies by airline | A partnership with each airline. | Gives access to fares a GDS lacks, but every airline is a separate integration. |
| **Aggregator / travel API** | A company that has already connected to GDSs, NDC airlines and low-cost carriers, and sells one modern API over all of them. It usually issues tickets as the accredited agent for you. | **Duffel**, Travelfusion | Sign up and get an API key; test modes are typical. No accreditation needed. | Fastest way to real inventory. You pay its fees or margin, depend on one vendor, and see only the airlines and features it supports. |
| **Metasearch / affiliate API** | Search-only feeds that send the traveller to someone else's site to book. | Skyscanner partner APIs | An affiliate agreement. | No booking, payment or ticketing on your side: you earn a referral, and the booking use-cases disappear. |
| **Seeded / mock dataset** | Flights you invent and store yourself. | Your own fixtures | Nothing. | Free and fully controllable, but never expires, reprices or fails the way real inventory does. |

**In short:** GDSs and NDC are how the industry itself connects to airlines; aggregators like Duffel wrap both behind one API so a newcomer doesn't need contracts or accreditation.

## Stays

| Source | What it is | Examples | Trade-offs |
| --- | --- | --- | --- |
| **GDS hotel content** | The same GDSs also distribute hotel rates, mostly chains and corporate travel. | Amadeus, Sabre | Strong for chains; weak for independent properties. Same access barriers as for flights. |
| **Bedbank / wholesaler** | Companies that contract rooms in bulk from hotels and resell them to travel sellers at net rates. | Hotelbeds, WebBeds | Large inventory at negotiated prices; needs a commercial agreement. |
| **OTA affiliate API** | A big OTA's inventory, resold through its partner programme. | Expedia Rapid, Booking.com Demand API | Huge coverage with booking support; you sell on their terms. |
| **Aggregator / travel API** | One API over several of the sources above. | Duffel Stays | Same trade-off as for flights: quick to start, vendor-dependent. |
| **Own extranet (direct contracting)** | Property owners list their own rooms, rates and availability on your platform. | Booking.com's model for its own listings | Safar owns the inventory and the relationship, but must build the owner-facing tools and manage availability itself. |
| **Channel manager connection** | Hotels use a channel manager to push one set of rates and availability to many sites at once; you become one of its channels. | SiteMinder, Cloudbeds | The usual companion to an own extranet once properties list on several sites. |

## What Safar uses

- **Flights:** Duffel ([ADR 0002](../decisions/0002-book-flights-through-duffel.md)): real airline inventory with expiring offers and price changes, without contracts or accreditation.
- **Stays:** not decided. Duffel Stays would keep one supplier and one payment model. The [actors](../actors/actors.md) list also has a **Property Owner** who manages rooms and rates, which points to an own extranet. The hotels use-case should settle which, or whether both.
