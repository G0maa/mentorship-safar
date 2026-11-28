# Goal

A traveller pays for a flight offer and receives a confirmed booking, charged only once the supplier has confirmed it.

## Actor

- **Traveller** (primary): picks an offer, enters passengers, pays.
- **Payment Gateway** (external): Stripe. Authorizes, captures and voids the traveller's card payment.
- **Airline / Supplier** (external): Duffel. Turns the offer into a supplier order and takes payment from Safar's Duffel balance.
- **System** (administrative): expires unpaid bookings and retries stuck ones.

See [actors](../../../actors/actors.md).

## Assumptions

1. **Flights come from Duffel.** Safar books through Duffel's flights API rather than integrating airlines directly (NDC), going through a GDS such as Amadeus, or using a seeded dataset. Duffel gives one API across many airlines, a free test mode and offers with explicit expiry, which is enough to exercise real booking edge cases.
2. **Safar is the merchant of record.** Safar charges the traveller through its own gateway (Stripe) and pays Duffel from its prepaid Duffel balance (payment type `balance`). The traveller never pays Duffel directly. The alternative is in Note 1.
3. **Flights only, for now.** Hotels are in Safar's scope and will follow in a later use-case; Duffel Stays books through the same balance model, so the same pattern is expected to apply.
4. **Booking is paid in full up front** with a Duffel `instant` order. Duffel `hold` orders (reserve now, pay later) are left for later (Note 2).

## Preconditions

1. The traveller is signed in.
2. The traveller has picked an offer from a flight search, and the offer has not expired.
3. Safar's Duffel balance holds at least the offer's total, in the offer's currency.

## Business Rules

1. **The traveller is charged only for a confirmed booking.** Card money is authorized (held) first and captured only after Duffel confirms the supplier order. If the supplier order fails, the authorization is voided.
2. **The price the traveller authorizes is the price Duffel charges.** Safar re-fetches the offer immediately before creating the payment; if the price or currency changed, the traveller must accept the new price first.
3. **Only Stripe's webhook moves a booking forward.** The traveller's browser returning from the card step proves nothing; Safar acts on the signed `payment_intent.*` webhook.
4. **Each external event is processed at most once.** Webhooks are deduplicated by their event ID, and every state change is a conditional transition from an expected state, so duplicate or concurrent deliveries do nothing.
5. **A booking has a payment window** that ends at the offer's `expires_at`. A booking still unpaid at the end of its window expires.
6. **An unknown supplier outcome is never treated as a failure.** If the call to Duffel times out, Safar does not void the card until it has checked whether the supplier order was created.
7. **Card data never reaches Safar.** The card is entered in Stripe's own fields (Stripe Elements); Safar handles only Stripe IDs.
8. **Amounts are stored in minor units with their currency** (e.g. `43000`, `GBP`), converting from Duffel's decimal strings at the boundary.

## Main Success Scenario

1. Traveller submits the chosen offer and passenger details.
2. System fetches the offer from Duffel again and verifies it is still valid at the same price (BR 2).
3. System creates a booking in `PENDING_PAYMENT` and a Stripe PaymentIntent with `capture_method = manual` for the offer total, and returns the PaymentIntent's client secret.
4. Traveller enters card details in Stripe's fields and completes 3-D Secure if the bank asks for it.
5. Stripe authorizes the card and sends the `payment_intent.amount_capturable_updated` webhook.
6. System verifies the webhook signature, records the event, marks the payment `AUTHORIZED`, and moves the booking to `CONFIRMING`.
7. System creates a Duffel `instant` order for the offer and passengers, paid from the Duffel balance, with the booking ID in the order metadata.
8. Duffel confirms the order and returns its ID and the airline booking reference.
9. System captures the PaymentIntent.
10. System marks the payment `CAPTURED` and the booking `CONFIRMED`, storing the supplier order ID and booking reference.
11. Traveller sees the confirmed booking with its booking reference (by polling `GET /api/v1/bookings/{id}`).

## Exception Flows

- **2a. Offer expired or no longer available:** reject: "This offer is no longer available. Please search again."
- **2b. Offer price or currency changed:** reject with the new price: "The price has changed to {amount}. Please confirm to continue."
- **4a. Card declined or 3-D Secure failed:** Stripe sends `payment_intent.payment_failed`; the payment is marked `FAILED` for that attempt and the booking stays `PENDING_PAYMENT`, so the traveller can retry with another card within the payment window: "Your payment didn't go through. Please try another card."
- **4b. Payment window ends with no authorization:** System cancels the PaymentIntent and marks the booking `EXPIRED`: "This booking expired before payment was completed. Please search again."
- **6a. Duplicate or out-of-order webhook:** ignored (BR 4).
- **6b. Invalid webhook signature:** respond `400`, change nothing.
- **7a. Duffel rejects the order** (offer expired, price changed, seats gone, airline error): System voids the authorization; payment `VOIDED`, booking `FAILED`: "We couldn't confirm your flight with the airline. Your card has not been charged."
- **7b. Duffel balance is insufficient:** as 7a, and System alerts the System Admin.
- **7c. Duffel call times out or fails with an unknown result:** the booking stays `CONFIRMING`; the System retries step 7 later, first checking Duffel for an order carrying this booking's ID (BR 6). Once the outcome is known, continue at step 8 or at 7a.
- **9a. Capture fails:** System retries the capture. If it still fails, System cancels the Duffel order (a same-day cancellation is normally a free void), marks the payment `FAILED` and the booking `FAILED`, and alerts the System Admin: "We couldn't complete your payment, so your booking has been cancelled. You have not been charged."

## Postconditions

On success:

1. The booking is `CONFIRMED` and holds the Duffel order ID and the airline booking reference.
2. The payment is `CAPTURED` for exactly the offer total; the traveller has been charged once.
3. Safar's Duffel balance has been debited by the same amount.

On any failure, the traveller has not been charged: the authorization is voided, never captured, or was never made.

## State Machines

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PENDING_PAYMENT: offer re-validated
    PENDING_PAYMENT --> CONFIRMING: card authorized
    PENDING_PAYMENT --> EXPIRED: payment window ends
    CONFIRMING --> CONFIRMED: supplier order + capture succeed
    CONFIRMING --> FAILED: supplier rejects / capture fails
    CONFIRMED --> [*]
    FAILED --> [*]
    EXPIRED --> [*]
```

Booking. `CONFIRMED` is where the cancel-booking use-case will start.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> REQUIRES_PAYMENT: PaymentIntent created
    REQUIRES_PAYMENT --> REQUIRES_PAYMENT: attempt declined
    REQUIRES_PAYMENT --> AUTHORIZED: amount_capturable_updated
    REQUIRES_PAYMENT --> CANCELLED: booking expired
    AUTHORIZED --> CAPTURED: capture succeeds
    AUTHORIZED --> VOIDED: supplier order failed
    AUTHORIZED --> FAILED: capture fails after retries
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
        string status
        string offer_id "Duffel off_..."
        timestamp offer_expires_at
        bigint total_amount "minor units"
        string currency
        string supplier_order_id "Duffel ord_..., null until confirmed"
        string supplier_booking_reference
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
        string provider_payment_id "pi_..."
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
        uuid payment_id FK
        string provider
        string provider_event_id UK "evt_..."
        string type
        timestamp received_at
        timestamp processed_at
    }
```

| Table | Column | Purpose |
| --- | --- | --- |
| `booking` | `status` | Booking state machine above. |
| `booking` | `offer_id`, `offer_expires_at` | The Duffel offer being booked, and the end of the payment window (BR 5). |
| `booking` | `total_amount`, `currency` | Price the traveller accepted, in minor units (BR 2, BR 8). |
| `booking` | `supplier_order_id`, `supplier_booking_reference` | Duffel order ID and airline booking reference, set on confirmation. |
| `booking`, `payment` | `version` | Optimistic lock so concurrent webhooks and retries can't both transition (BR 4). |
| `payment` | `provider_payment_id` | Stripe PaymentIntent ID; also used as the Stripe idempotency key's base. |
| `payment` | `status`, `authorized_at`, `captured_at`, `voided_at` | Payment state machine and its audit trail. |
| `payment_event` | `provider_event_id` (unique) | Deduplicates webhooks (BR 4) and records every provider event received. |

Deliberately **not** stored:

- **Card details**: they never reach Safar (BR 7).
- **Passport and identity-document numbers**: sent to Duffel at step 7 and kept there; Safar keeps only what it shows on the booking.
- **The Duffel balance payment**: it is part of the Duffel order, which Safar references by `supplier_order_id`.

## Diagram

### Flowchart

```mermaid
flowchart TD
    Start([Traveller submits offer + passengers]) --> Refetch[Re-fetch offer from Duffel]
    Refetch --> Valid{Still available,<br/>same price?}
    Valid -- Expired --> R1[/Reject: offer no longer available/]
    Valid -- Price changed --> R2[/Reject: price changed, confirm new price/]
    Valid -- Yes --> Create[Create booking PENDING_PAYMENT<br/>+ PaymentIntent, manual capture]
    Create --> Card[Traveller enters card, 3-D Secure]
    Card --> Auth{Authorized<br/>before window ends?}
    Auth -- Declined --> Retry[/Payment failed, try another card/] --> Card
    Auth -- Window ended --> Expire[Cancel PaymentIntent<br/>booking EXPIRED]
    Auth -- Yes, via webhook --> Confirming[Payment AUTHORIZED<br/>booking CONFIRMING]
    Confirming --> Order[Create Duffel instant order<br/>paid from balance]
    Order --> OrderOk{Duffel result?}
    OrderOk -- Unknown / timeout --> Check[Later: check Duffel for order<br/>with this booking ID] --> OrderOk
    OrderOk -- Rejected --> Void[Void authorization<br/>booking FAILED, not charged]
    OrderOk -- Confirmed --> Capture[Capture PaymentIntent]
    Capture --> CapOk{Captured?}
    CapOk -- Fails after retries --> Cancel[Cancel Duffel order<br/>booking FAILED, alert admin]
    CapOk -- Yes --> Done([Booking CONFIRMED<br/>with airline reference])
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
    W->>API: POST /api/v1/bookings
    API->>D: GET /air/offers/{id}
    D-->>API: offer (price, expires_at)
    API->>DB: insert booking PENDING_PAYMENT
    API->>S: create PaymentIntent (manual capture)
    S-->>API: pi_..., client_secret
    API->>DB: insert payment REQUIRES_PAYMENT
    API-->>W: 201 {bookingId, clientSecret}

    T->>W: Enter card
    W->>S: confirmCardPayment(clientSecret)
    S-->>T: 3-D Secure challenge (if required)
    S-->>W: requires_capture
    W->>API: GET /api/v1/bookings/{id} (polls)

    S->>API: webhook payment_intent.amount_capturable_updated
    API->>DB: insert payment_event (dedupe)
    API->>DB: payment AUTHORIZED, booking CONFIRMING
    API-->>S: 200

    API->>D: POST /air/orders (instant, balance, metadata.booking_id)
    D-->>API: ord_..., booking_reference
    API->>S: capture PaymentIntent
    S-->>API: succeeded
    API->>DB: payment CAPTURED, booking CONFIRMED

    W->>API: GET /api/v1/bookings/{id}
    API-->>W: CONFIRMED + booking reference
    W-->>T: Booking confirmed
```

Steps after the webhook's `200` run asynchronously, so the webhook is acknowledged quickly and a slow Duffel call can't make Stripe redeliver it.

## Pseudocode

```text
// POST /api/v1/bookings
createBooking(traveller, offerId, passengers, acceptedAmount, acceptedCurrency):
    offer = duffel.getOffer(offerId)
    if offer is missing or offer.expiresAt <= now:
        reject "This offer is no longer available. Please search again."
    if offer.total != (acceptedAmount, acceptedCurrency):
        reject "The price has changed to {offer.total}. Please confirm to continue."

    in transaction:
        booking = Booking(traveller, offer, passengers, status = PENDING_PAYMENT,
                          windowEndsAt = offer.expiresAt)
        save booking
        intent = stripe.createPaymentIntent(
            amount = offer.total.minorUnits, currency = offer.currency,
            captureMethod = MANUAL,
            metadata = { bookingId: booking.id },
            idempotencyKey = "create-" + booking.id)
        save Payment(booking, intent.id, status = REQUIRES_PAYMENT, amount = offer.total)
    return { bookingId: booking.id, clientSecret: intent.clientSecret }


// POST /webhooks/stripe
onStripeWebhook(rawBody, signatureHeader):
    event = stripe.verifyAndParse(rawBody, signatureHeader)   // 400 if invalid
    if paymentEvents.exists(event.id):
        return 200                                            // duplicate (BR 4)

    in transaction:
        payment = payments.findByProviderId(event.paymentIntentId)
        save PaymentEvent(payment, event.id, event.type)
        switch event.type:
            "payment_intent.amount_capturable_updated":
                if payment.transition(REQUIRES_PAYMENT -> AUTHORIZED)
                   and payment.booking.transition(PENDING_PAYMENT -> CONFIRMING):
                    enqueue confirmWithSupplier(payment.booking.id)
            "payment_intent.payment_failed":
                payment.lastFailureReason = event.failureReason   // stays REQUIRES_PAYMENT
    return 200


// background job
confirmWithSupplier(bookingId):
    booking = bookings.get(bookingId)
    if booking.status != CONFIRMING: return               // already handled

    order = duffel.findOrderByMetadata(bookingId)          // recover from a lost reply (BR 6)
    if order is none:
        try:
            order = duffel.createOrder(type = INSTANT, offer = booking.offerId,
                passengers = booking.passengers,
                payments = [{ type: BALANCE, amount: booking.total, currency: booking.currency }],
                metadata = { bookingId: booking.id })
        catch DuffelRejected as e:
            stripe.cancelPaymentIntent(booking.payment.providerId)    // void
            booking.payment.transition(AUTHORIZED -> VOIDED)
            booking.fail(e.reason)                                     // CONFIRMING -> FAILED
            if e.reason == INSUFFICIENT_BALANCE: alertAdmin(booking)
            return
        catch Timeout or UnknownError:
            retry confirmWithSupplier(bookingId) later with backoff
            return

    booking.recordSupplierOrder(order.id, order.bookingReference)
    capture(booking)


capture(booking):
    try:
        stripe.capturePaymentIntent(booking.payment.providerId,
                                    idempotencyKey = "capture-" + booking.id)
                                    with retries
        booking.payment.transition(AUTHORIZED -> CAPTURED)
        booking.confirm()                                  // CONFIRMING -> CONFIRMED
    catch CaptureFailed as e:
        duffel.cancelOrder(booking.supplierOrderId)        // quote + confirm cancellation
        booking.payment.transition(AUTHORIZED -> FAILED)
        booking.fail("capture failed: " + e.reason)
        alertAdmin(booking)


// scheduled, every minute
expireUnpaidBookings():
    for booking in bookings.where(status = PENDING_PAYMENT and windowEndsAt <= now):
        if stripe.getPaymentIntent(booking.payment.providerId).status == requires_capture:
            continue                                       // webhook in flight; let it win
        stripe.cancelPaymentIntent(booking.payment.providerId)
        booking.payment.transition(REQUIRES_PAYMENT -> CANCELLED)
        booking.transition(PENDING_PAYMENT -> EXPIRED)
```

# Notes

1. **Alternative not taken: Duffel Payments.** Duffel can collect the traveller's card itself: its payment component tokenizes the card and runs 3-D Secure, and the order is paid with that card instead of Safar's balance. Safar would only store the outcome: no gateway account, no authorize/capture/void and no webhook handling of its own. It is much less to build, and that is why it was not chosen: designing payment handling is part of this project's goal.
2. **Later extension: hold orders.** Some airlines let Duffel create a `hold` order that reserves seats and guarantees the price until `payment_required_by`, paid later with `POST /air/payments`. It would allow "reserve now, pay later", but needs an `instant` fallback for airlines without holds and a job to release lapsed holds.
3. **Later use-cases:** cancelling a booking and refunding the traveller (including Duffel airline credits), and paying for hotel stays. Exception 9a uses Duffel's cancellation only as an internal compensation step.
4. **Out of scope:** Safar's markup or service fee (the traveller pays exactly the offer total), currency conversion, saved cards, and partial payments.
5. **Open, to settle when planning:** whether Duffel supports looking up an order by metadata or an idempotency key on order creation (needed by 7c); otherwise the recovery check lists recent orders and matches `metadata.booking_id`. Also, what happens when the offer currency differs from the Duffel balance currency.
6. A Stripe card authorization stays capturable for about 7 days; this flow captures within seconds, so authorization expiry only matters if supplier confirmation is stuck in 7c for days.
