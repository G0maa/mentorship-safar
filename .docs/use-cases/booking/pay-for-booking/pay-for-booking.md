# Goal

A traveller pays for a flight offer and receives a confirmed booking, charged only once the supplier has confirmed it.

## Actor

- **Traveller** (primary): picks an offer, enters passengers, pays.
- **Payment Gateway** (external): Stripe. Authorizes, captures and voids the traveller's card payment.
- **Airline / Supplier** (external): Duffel. Turns the offer into a supplier order and takes payment from Safar's Duffel balance.
- **System** (administrative): expires unpaid bookings and resumes stuck ones.
- **System Admin** (administrative): resolves bookings the System cannot settle on its own (`NEEDS_ATTENTION`).

See [actors](../../../actors/actors.md).

## Assumptions

1. **Flights come from Duffel** ([ADR 0002](../../../decisions/0002-book-flights-through-duffel.md)). Safar books through Duffel's flights API rather than integrating airlines directly (NDC), going through a GDS such as Amadeus, or using a seeded dataset.
2. **Safar is the merchant of record** ([ADR 0003](../../../decisions/0003-safar-is-merchant-of-record-with-stripe.md)). Safar charges the traveller through Stripe and pays Duffel from its prepaid Duffel balance (payment type `balance`). The traveller never pays Duffel directly. The alternative is in Note 1.
3. **Flights only, for now.** Hotels are in Safar's scope and will follow in a later use-case; Duffel Stays books through the same balance model, so the same pattern is expected to apply.
4. **Booking is paid in full up front** with a Duffel `instant` order. Duffel `hold` orders (reserve now, pay later) are left for later (Note 2).

## Preconditions

1. The traveller is signed in.
2. The traveller has picked an offer from a flight search.

## Business Rules

1. **The traveller is charged only for a confirmed booking.** Card money is authorized (held) first and captured only after Duffel confirms a paid supplier order. If the supplier order fails, the authorization is voided.
2. **The price the traveller authorizes is the price Duffel charges.** Safar re-fetches the offer immediately before creating the payment; if the price or currency changed, the traveller must accept the new price first.
3. **Safar acts on provider state, not on the browser.** The traveller's browser returning from the card step proves nothing; bookings move on signed Stripe webhooks, or on Safar reading the PaymentIntent from Stripe when a webhook is missing.
4. **Each external event is processed at most once.** Webhooks are deduplicated by event ID, and every state change is a conditional transition from an expected state, so duplicate or concurrent deliveries do nothing.
5. **A booking has a payment window** that ends 2 minutes before the offer's `expires_at`, leaving time to book with Duffel after authorization. A booking still unpaid at the end of its window expires.
6. **An unknown provider outcome is never treated as a failure.** If a call to Duffel or Stripe times out or errors ambiguously, Safar reads the provider's state before voiding, compensating or telling the traveller anything.
7. **One active booking per traveller and offer.** `POST /api/v1/bookings` takes an `Idempotency-Key`; a replay, or a second request for an offer the traveller already has an active booking for, returns the existing booking.
8. **One supplier attempt at a time.** A worker takes a lease on the booking before calling Duffel, so retries and sweeps never book the same offer twice in parallel.
9. **When in doubt, a person decides.** Any case where Safar may have paid Duffel without collecting from the traveller, or collected without a ticket, moves the booking to `NEEDS_ATTENTION` and alerts the System Admin instead of guessing.
10. **Card data never reaches Safar.** The card is entered in Stripe's Payment Element; Safar handles only Stripe IDs.
11. **Amounts are stored in minor units with their currency** (e.g. `43000`, `GBP`), converting from Duffel's decimal strings at the boundary.

## Main Success Scenario

1. Traveller submits the chosen offer and passenger details, with an `Idempotency-Key`.
2. System fetches the offer from Duffel again and verifies it is still valid at the same price, and that the passengers match the offer's passengers and identity-document requirements (BR 2).
3. System creates a booking in `PENDING_PAYMENT` with its payment window (BR 5), commits, then creates a Stripe PaymentIntent with `capture_method = manual` for the offer total and returns its client secret.
4. Traveller enters card details in Stripe's Payment Element and completes 3-D Secure if the bank asks for it.
5. Stripe authorizes the card and sends the `payment_intent.amount_capturable_updated` webhook.
6. System verifies the webhook signature, records the event, marks the payment `AUTHORIZED`, moves the booking to `CONFIRMING`, and schedules supplier confirmation in the same transaction.
7. System takes the supplier lease, checks with Stripe that the PaymentIntent is still capturable for the booking total, and creates a Duffel `instant` order for the offer and passengers, paid from the Duffel balance, with the booking ID in the order metadata.
8. Duffel returns the order with `payment_status.paid_at` set and the airline booking reference; System stores both on the booking and commits.
9. System captures the PaymentIntent.
10. System marks the payment `CAPTURED` and the booking `CONFIRMED`.
11. Traveller sees the confirmed booking with its booking reference (the client polls `GET /api/v1/bookings/{id}`; the flow completes whether or not anyone is polling).

## Exception Flows

- **1a. Replay or duplicate request** (same `Idempotency-Key`, or an active booking already exists for this traveller and offer): return the existing booking and its client secret (BR 7).
- **2a. Offer expired or no longer available:** reject: "This offer is no longer available. Please search again."
- **2b. Offer price or currency changed:** reject with the new price: "The price has changed to {amount}. Please confirm to continue."
- **2c. Passenger details don't match the offer** (count, types, missing identity documents the route requires): reject: "Please check the passenger details: {problem}."
- **3a. Stripe is unavailable when creating the PaymentIntent:** the booking stays `PENDING_PAYMENT` without a PaymentIntent; reject: "Payments are temporarily unavailable. Please try again." A retry with the same `Idempotency-Key` resumes the booking; otherwise it expires (4b).
- **4a. Card declined or 3-D Secure failed:** Stripe sends `payment_intent.payment_failed`; System records the reason on the payment, which stays `REQUIRES_PAYMENT`, and the booking stays `PENDING_PAYMENT`, so the traveller can retry with another card within the window: "Your payment didn't go through. Please try another card."
- **4b. Payment window ends with no authorization:** System moves the booking to `EXPIRED` first, then cancels the PaymentIntent: "This booking expired before payment was completed. Please search again."
- **4c. Payment window ends with the card authorized but no webhook processed:** System applies step 6 itself from the PaymentIntent's state (BR 3).
- **6a. Duplicate or concurrent webhook:** ignored (BR 4).
- **6b. Invalid webhook signature:** respond `400`, change nothing.
- **6c. Authorization arrives after the booking expired or failed:** System voids the authorization at once, so nothing stays held on the traveller's card.
- **6d. Webhook for a PaymentIntent Safar doesn't know:** recorded and acknowledged with `200`, no other change.
- **7a. PaymentIntent no longer capturable:** don't call Duffel; mark the payment `FAILED` and the booking `FAILED`: "We couldn't complete your payment. You have not been charged."
- **7b. Duffel rejects the order** (offer expired, price changed, seats gone, airline error), and no earlier attempt for this booking had an unknown outcome: System voids the authorization; payment `VOIDED`, booking `FAILED`: "We couldn't confirm your flight with the airline. Your card has not been charged."
- **7c. Duffel balance is insufficient:** as 7b, and System alerts the System Admin.
- **7d. Duffel call times out or fails with an unknown result:** System marks the booking's supplier outcome as unknown and keeps it `CONFIRMING`, then retries step 7 later. Each retry first lists recent Duffel orders and matches on `offer_id` and `metadata.booking_id`; a match continues at step 8. A rejection after an unknown outcome is not trusted as 7b (the first attempt may have booked the offer): the booking goes to `NEEDS_ATTENTION`. After 6 hours without an answer, likewise.
- **8a. Duffel returns an order that is not paid** (`payment_status.paid_at` is null): treat as 7d.
- **9a. Capture outcome unknown:** System reads the PaymentIntent. `succeeded` continues at step 10; `requires_capture` retries the capture later; anything else continues at 9b.
- **9b. Capture definitively rejected** (PaymentIntent cancelled, or authorization expired): System requests a Duffel cancellation quote. If it refunds the full amount to the Duffel balance, System confirms the cancellation and marks the payment `FAILED` and the booking `FAILED`: "We couldn't complete your payment, so your booking has been cancelled. You have not been charged." Otherwise the booking goes to `NEEDS_ATTENTION` with the quote.

## Postconditions

On success:

1. The booking is `CONFIRMED` and holds the Duffel order ID and the airline booking reference.
2. The payment is `CAPTURED` for exactly the offer total; the traveller has been charged once.
3. Safar's Duffel balance has been debited by the same amount.

On `FAILED` or `EXPIRED`: the traveller has not been charged (the authorization was voided, never captured, or never made), and Safar's Duffel balance has not been debited, or has been refunded in full.

On `NEEDS_ATTENTION`: the System Admin has been alerted with the booking, the PaymentIntent and the Duffel order or quote, and nothing is voided or refunded automatically.

## State Machines

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PENDING_PAYMENT: offer re-validated
    PENDING_PAYMENT --> CONFIRMING: card authorized
    PENDING_PAYMENT --> EXPIRED: payment window ends
    CONFIRMING --> CONFIRMED: paid supplier order + capture
    CONFIRMING --> FAILED: supplier rejects / not capturable
    CONFIRMING --> NEEDS_ATTENTION: outcome can't be settled
    CONFIRMED --> [*]
    FAILED --> [*]
    EXPIRED --> [*]
```

Booking. `CONFIRMED` is where the cancel-booking use-case will start. The System Admin moves a `NEEDS_ATTENTION` booking to `CONFIRMED` or `FAILED` by hand.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> REQUIRES_PAYMENT: booking created
    REQUIRES_PAYMENT --> REQUIRES_PAYMENT: attempt declined
    REQUIRES_PAYMENT --> AUTHORIZED: amount_capturable_updated
    REQUIRES_PAYMENT --> CANCELLED: booking expired
    AUTHORIZED --> CAPTURED: capture succeeds
    AUTHORIZED --> VOIDED: supplier order failed / late authorization
    AUTHORIZED --> FAILED: not capturable
```

Payment. A declined attempt is recorded (`last_failure_reason`) without leaving `REQUIRES_PAYMENT`, because Stripe lets the same PaymentIntent be retried with another card.

## Data Model

Stack and migrations are not chosen yet; the tables below are logical. The full model is in the [ERD](../../../domain/erd.md).

```mermaid
erDiagram
    TRAVELLER ||--o{ BOOKING : places
    BOOKING ||--|{ BOOKING_PASSENGER : "travels with"
    BOOKING ||--|| PAYMENT : "paid by"
    PAYMENT ||--o{ PAYMENT_EVENT : "changed by"

    BOOKING {
        uuid id PK
        uuid traveller_id FK
        string idempotency_key "unique per traveller"
        string status
        string offer_id "Duffel off_..."
        timestamp offer_expires_at
        timestamp payment_window_ends_at
        bigint total_amount "minor units"
        string currency
        string supplier_order_id "Duffel ord_..."
        string supplier_booking_reference
        timestamp supplier_lease_until
        boolean supplier_outcome_unknown
        timestamp supplier_first_attempt_at
        string failure_reason
        timestamp created_at
        timestamp confirmed_at
        int version
    }
    BOOKING_PASSENGER {
        uuid id PK
        uuid booking_id FK
        string supplier_passenger_id "Duffel pas_..."
        string type
        string given_name
        string family_name
        date born_on
    }
    PAYMENT {
        uuid id PK
        uuid booking_id FK
        string provider "STRIPE"
        string provider_payment_id "pi_..., null until created"
        string status
        bigint amount "minor units"
        string currency
        string last_failure_reason
        timestamp authorized_at
        timestamp captured_at
        timestamp voided_at
        int version
    }
    PAYMENT_EVENT {
        uuid id PK
        uuid payment_id FK "null for unknown PaymentIntents"
        string provider
        string provider_event_id UK "evt_..."
        string type
        timestamp received_at
        timestamp processed_at
    }
```

| Table | Column | Purpose |
| --- | --- | --- |
| `booking` | `idempotency_key` | Unique with `traveller_id`; replays return the same booking (BR 7). A partial unique index on `(traveller_id, offer_id)` over active statuses backs it up. |
| `booking` | `status` | Booking state machine above. |
| `booking` | `offer_id`, `offer_expires_at`, `payment_window_ends_at` | The Duffel offer being booked, and the window derived from its expiry (BR 5). |
| `booking` | `total_amount`, `currency` | Price the traveller accepted, in minor units (BR 2, BR 11). |
| `booking` | `supplier_order_id`, `supplier_booking_reference` | Duffel order and airline booking reference, committed as soon as Duffel returns them, before capture. |
| `booking` | `supplier_lease_until` | The supplier lease (BR 8). |
| `booking` | `supplier_outcome_unknown`, `supplier_first_attempt_at` | Whether an earlier Duffel call had an unknown result, and when attempts started, for 7d's trust rule and 6-hour cap. |
| `booking`, `payment` | `version` | Optimistic lock so concurrent webhooks and jobs can't both transition (BR 4). |
| `payment` | `provider_payment_id` | Stripe PaymentIntent ID. Stripe idempotency keys are derived from `booking.id` (`create-…`, `capture-…`). |
| `payment` | `status`, `authorized_at`, `captured_at`, `voided_at` | Payment state machine and its audit trail. |
| `payment_event` | `provider_event_id` (unique) | Deduplicates webhooks (BR 4) and records every event received; `processed_at` is set once handled. |

Deliberately **not** stored:

- **Card details**: they never reach Safar (BR 10).
- **Passport and identity-document numbers**: sent to Duffel at step 7 and kept there; Safar keeps only what it shows on the booking.
- **The Duffel balance payment**: it is part of the Duffel order, which Safar references by `supplier_order_id`.

## Diagram

### Flowchart

```mermaid
flowchart TD
    Start([Traveller submits offer + passengers]) --> Dup{Same key or active<br/>booking for offer?}
    Dup -- Yes --> Existing([Return existing booking])
    Dup -- No --> Refetch[Re-fetch offer from Duffel]
    Refetch --> Valid{Available, same price,<br/>passengers match?}
    Valid -- No --> R1[/Reject: expired, price changed<br/>or passenger problem/]
    Valid -- Yes --> Create[Create booking PENDING_PAYMENT<br/>then PaymentIntent, manual capture]
    Create --> Card[Traveller enters card, 3-D Secure]
    Card --> Auth{Authorized<br/>before window ends?}
    Auth -- Declined --> Retry[/Payment failed, try another card/] --> Card
    Auth -- Window ended --> Expire[Booking EXPIRED<br/>then cancel PaymentIntent]
    Auth -- Yes --> Confirming[Payment AUTHORIZED<br/>booking CONFIRMING]
    Confirming --> Capturable{PaymentIntent<br/>still capturable?}
    Capturable -- No --> F0[Booking FAILED, not charged]
    Capturable -- Yes --> Order[Take lease, create Duffel<br/>instant order paid from balance]
    Order --> OrderOk{Duffel result?}
    OrderOk -- Unknown / unpaid --> Check[Retry later: match recent orders<br/>on offer_id + booking_id] --> OrderOk
    OrderOk -- Rejected, no earlier unknown --> Void[Void authorization<br/>booking FAILED, not charged]
    OrderOk -- Rejected after unknown,<br/>or 6 h without answer --> Attn[Booking NEEDS_ATTENTION<br/>alert admin]
    OrderOk -- Paid order --> Capture[Store order, capture PaymentIntent]
    Capture --> CapOk{Capture result?}
    CapOk -- Unknown --> Read[Read PaymentIntent from Stripe] --> CapOk
    CapOk -- Rejected --> Quote{Cancellation refunds<br/>full amount to balance?}
    Quote -- Yes --> F1[Cancel Duffel order<br/>booking FAILED, not charged]
    Quote -- No --> Attn
    CapOk -- Succeeded --> Done([Booking CONFIRMED<br/>with airline reference])
```

### Sequence Diagram

```mermaid
sequenceDiagram
    actor T as Traveller
    participant W as Web client
    participant API as Safar API
    participant DB as Database
    participant S as Stripe
    participant D as Duffel

    T->>W: Book offer + passengers
    W->>API: POST /api/v1/bookings (Idempotency-Key)
    API->>D: GET /air/offers/{id}
    D-->>API: offer (price, expires_at, passengers)
    API->>DB: insert booking PENDING_PAYMENT + payment REQUIRES_PAYMENT
    API->>S: create PaymentIntent (manual capture, key create-{bookingId})
    S-->>API: pi_..., client_secret
    API->>DB: store pi_...
    API-->>W: 201 {bookingId, clientSecret}

    T->>W: Enter card
    W->>S: confirmPayment(clientSecret)
    S-->>T: 3-D Secure challenge (if required)
    S-->>W: requires_capture
    W->>API: GET /api/v1/bookings/{id} (polls)

    S->>API: webhook payment_intent.amount_capturable_updated
    API->>DB: insert payment_event, payment AUTHORIZED,<br/>booking CONFIRMING, schedule job (one transaction)
    API-->>S: 200

    API->>DB: take supplier lease
    API->>S: retrieve PaymentIntent
    S-->>API: requires_capture, amount_capturable
    API->>D: POST /air/orders (instant, balance, metadata.booking_id)
    D-->>API: ord_..., paid_at, booking_reference
    API->>DB: store supplier order
    API->>S: capture PaymentIntent (key capture-{bookingId})
    S-->>API: succeeded
    API->>DB: payment CAPTURED, booking CONFIRMED

    W->>API: GET /api/v1/bookings/{id}
    API-->>W: CONFIRMED + booking reference
    W-->>T: Booking confirmed
```

Supplier confirmation runs as a database-backed job scheduled in the webhook's transaction, so the webhook is acknowledged quickly and a crash after commit can't lose the work.

## Pseudocode

```text
// POST /api/v1/bookings
createBooking(traveller, idempotencyKey, offerId, passengers, acceptedAmount, acceptedCurrency):
    existing = bookings.findByKey(traveller, idempotencyKey)
               ?: bookings.findActive(traveller, offerId)
    if existing:
        return resume(existing)                            // 1a; creates the intent if 3a left none

    offer = duffel.getOffer(offerId)
    if offer is missing or offer.expiresAt <= now + 2 minutes:
        reject "This offer is no longer available. Please search again."
    if offer.total != (acceptedAmount, acceptedCurrency):
        reject "The price has changed to {offer.total}. Please confirm to continue."
    if not passengersMatch(offer, passengers):
        reject "Please check the passenger details: {problem}."

    in transaction:                                        // unique indexes back up the checks above
        booking = Booking(traveller, idempotencyKey, offer, passengers,
                          status = PENDING_PAYMENT,
                          paymentWindowEndsAt = offer.expiresAt - 2 minutes)
        save booking
        save Payment(booking, status = REQUIRES_PAYMENT, amount = offer.total)
    return resume(booking)

resume(booking):
    if booking.payment.providerId is null:
        intent = stripe.createPaymentIntent(
            amount = booking.total.minorUnits, currency = booking.currency,
            captureMethod = MANUAL, metadata = { bookingId: booking.id },
            idempotencyKey = "create-" + booking.id)       // 3a: on failure, reject "temporarily unavailable"
        booking.payment.providerId = intent.id
    return { bookingId: booking.id, clientSecret: stripe.clientSecret(booking.payment) }


// POST /webhooks/stripe
onStripeWebhook(rawBody, signatureHeader):
    event = stripe.verifyAndParse(rawBody, signatureHeader)   // 400 if invalid
    in transaction:
        insert PaymentEvent(event.id, event.type)             // unique violation: duplicate, return 200
        payment = payments.findByProviderId(event.paymentIntentId)
        if payment is none: return 200                        // 6d
        event.payment = payment
        switch event.type:
            "payment_intent.amount_capturable_updated":
                markAuthorized(payment)
            "payment_intent.payment_failed":
                payment.lastFailureReason = event.failureReason   // stays REQUIRES_PAYMENT
        event.processedAt = now
    return 200

markAuthorized(payment):                                   // also called by expireUnpaidBookings (4c)
    if payment.transition(REQUIRES_PAYMENT -> AUTHORIZED)
       and payment.booking.transition(PENDING_PAYMENT -> CONFIRMING):
        schedule confirmWithSupplier(payment.booking.id)   // same transaction
    else if payment.booking.status in (EXPIRED, FAILED):
        stripe.cancelPaymentIntent(payment.providerId)     // 6c: void the late authorization
        payment.transition(-> VOIDED)


// database-backed job
confirmWithSupplier(bookingId):
    booking = bookings.get(bookingId)
    if booking.status != CONFIRMING or not booking.takeSupplierLease(): return

    if booking.supplierOrderId is null:
        order = findOrCreateOrder(booking)
        if order is none: return                           // retry scheduled, failed or escalated
        in transaction: booking.recordSupplierOrder(order.id, order.bookingReference)
    capture(booking)

findOrCreateOrder(booking):
    if booking.supplierOutcomeUnknown:
        order = duffel.listRecentOrders().find(o -> o.offerId == booking.offerId
                                               and o.metadata.bookingId == booking.id)
        if order and order.paidAt: return order

    intent = stripe.getPaymentIntent(booking.payment.providerId)
    if intent.status != requires_capture or intent.amountCapturable != booking.total:
        booking.payment.transition(AUTHORIZED -> FAILED)
        booking.fail("payment not capturable")             // 7a
        return none

    try:
        order = duffel.createOrder(type = INSTANT, offer = booking.offerId,
            passengers = booking.passengers,
            payments = [{ type: BALANCE, amount: booking.total, currency: booking.currency }],
            metadata = { bookingId: booking.id })
        if order.paidAt is null: throw UnknownOutcome      // 8a
        return order
    catch DuffelRejected as e:
        if booking.supplierOutcomeUnknown:
            booking.needsAttention("rejected after an unknown attempt: " + e.reason)
            return none
        stripe.cancelPaymentIntent(booking.payment.providerId)    // void, 7b
        booking.payment.transition(AUTHORIZED -> VOIDED)
        booking.fail(e.reason)
        if e.reason == INSUFFICIENT_BALANCE: alertAdmin(booking)  // 7c
        return none
    catch Timeout or UnknownOutcome:
        booking.supplierOutcomeUnknown = true
        if now - booking.supplierFirstAttemptAt > 6 hours:
            booking.needsAttention("supplier outcome unknown for 6 hours")
        else:
            schedule confirmWithSupplier(booking.id) later with backoff
        return none


capture(booking):
    try:
        stripe.capturePaymentIntent(booking.payment.providerId,
                                    idempotencyKey = "capture-" + booking.id)
    catch Timeout or UnknownError:                         // 9a
        intent = stripe.getPaymentIntent(booking.payment.providerId)
        if intent.status == requires_capture:
            schedule confirmWithSupplier(booking.id) later; return
        if intent.status != succeeded:
            compensate(booking); return
    catch CaptureRejected:
        compensate(booking); return
    booking.payment.transition(AUTHORIZED -> CAPTURED)
    booking.confirm()                                      // CONFIRMING -> CONFIRMED

compensate(booking):                                       // 9b
    quote = duffel.createOrderCancellation(booking.supplierOrderId)
    if quote.refundTo == BALANCE and quote.refundAmount == booking.total:
        duffel.confirmOrderCancellation(quote.id)
        booking.payment.transition(AUTHORIZED -> FAILED)
        booking.fail("capture rejected")
    else:
        booking.needsAttention("capture rejected; cancellation quote " + quote.id)


// scheduled, every minute
expireUnpaidBookings():
    for booking in bookings.where(status = PENDING_PAYMENT and paymentWindowEndsAt <= now):
        if booking.payment.providerId is not null
           and stripe.getPaymentIntent(booking.payment.providerId).status == requires_capture:
            markAuthorized(booking.payment)                // 4c: missed webhook
            continue
        if booking.transition(PENDING_PAYMENT -> EXPIRED): // claim first, then touch Stripe
            booking.payment.transition(REQUIRES_PAYMENT -> CANCELLED)
            if booking.payment.providerId is not null:
                stripe.cancelPaymentIntent(booking.payment.providerId)   // retried until it succeeds

// scheduled, every 5 minutes
resumeStuckConfirmations():
    for booking in bookings.where(status = CONFIRMING and supplierLeaseUntil < now
                                  and no confirmWithSupplier job scheduled):
        schedule confirmWithSupplier(booking.id)
```

# Notes

1. **Alternative not taken: Duffel Payments.** Duffel can collect the traveller's card itself: its payment component tokenizes the card and runs 3-D Secure, and the order is paid with that card instead of Safar's balance. Safar would only store the outcome: no gateway account, no authorize/capture/void and no webhook handling of its own. It is much less to build, and that is why it was not chosen: designing payment handling is part of this project's goal.
2. **Later extension: hold orders.** Some airlines let Duffel create a `hold` order that reserves seats and guarantees the price until `payment_required_by`, paid later with `POST /air/payments`. It would allow "reserve now, pay later", but needs an `instant` fallback for airlines without holds and a job to release lapsed holds.
3. **Later use-cases:** cancelling a booking and refunding the traveller (including Duffel airline credits), and paying for hotel stays. Exception 9b uses Duffel's cancellation only as an internal compensation step; whether a cancellation refunds in full, to the balance or as airline credits depends on the airline, which is why anything short of a full balance refund goes to a person.
4. **Out of scope:** Safar's markup or service fee (the traveller pays exactly the offer total), currency conversion, saved cards, and partial payments.
5. **Open, to settle when planning:** whether Duffel refuses a second order for an offer that is already booked (if so, that is the real double-booking guard, and 7d's recovery becomes simpler); which list-orders filters narrow the recovery search; whether Duffel exposes the balance so step 2 can fail fast instead of relying on 7c; and what happens when the offer currency differs from the balance currency.
6. **Authorization lifetime.** A Stripe card authorization stays capturable for about 7 days, but only about 5 for some Visa transactions. The 6-hour cap in 7d keeps every capture well inside that.
7. **The 2-minute margin** in BR 5 is a starting value, to be tuned once real Duffel order latency is measured.
