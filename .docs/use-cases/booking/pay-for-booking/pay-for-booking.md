**Contents**

- [Goal](#goal) · [Actor](#actor) · [Assumptions](#assumptions) · [Preconditions](#preconditions)
- [Business Rules](#business-rules)
- [Main Success Scenario](#main-success-scenario) · [Exception Flows](#exception-flows) · [Postconditions](#postconditions)
- [State Machines](#state-machines) · [Data Model](#data-model)
- [Diagram](#diagram): [Flowchart](#flowchart) · [Sequence Diagram](#sequence-diagram)
- [Pseudocode](#pseudocode): [Create a booking](#create-a-booking) · [Stripe webhook](#handle-a-stripe-webhook) · [Confirm with the supplier](#confirm-with-the-supplier) · [Capture, or compensate](#capture-or-compensate) · [Scheduled jobs](#scheduled-jobs)
- [Notes](#notes)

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

Adds `booking`, `booking_passenger`, `payment` and `payment_event`. Columns, their purpose and what is deliberately not stored are in the [ERD](../../../domain/erd.md#booking-and-payment).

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

Java-flavoured pseudocode: names and control flow are meant to be read, not compiled. Exception and rule numbers in comments refer to the sections above.

### Create a booking

`POST /api/v1/bookings`

```java
BookingResponse createBooking(Traveller traveller, String idempotencyKey, String offerId,
                              List<Passenger> passengers, Money acceptedPrice) {
    Booking existing = bookings.findByKey(traveller, idempotencyKey)
            .or(() -> bookings.findActive(traveller, offerId))
            .orElse(null);
    if (existing != null) {
        return resume(existing);                     // 1a; creates the intent if 3a left none
    }

    Offer offer = duffel.getOffer(offerId);
    if (offer == null || offer.expiresAt().isBefore(now().plusMinutes(2))) {
        throw reject("This offer is no longer available. Please search again.");      // 2a
    }
    if (!offer.total().equals(acceptedPrice)) {
        throw reject("The price has changed to " + offer.total() + ". Please confirm to continue."); // 2b
    }
    if (!passengersMatch(offer, passengers)) {
        throw reject("Please check the passenger details: " + problem);                 // 2c
    }

    Booking booking = inTransaction(() -> {          // unique indexes back up the checks above
        Booking b = bookings.save(new Booking(traveller, idempotencyKey, offer, passengers,
                PENDING_PAYMENT, offer.expiresAt().minusMinutes(2)));
        payments.save(new Payment(b, REQUIRES_PAYMENT, offer.total()));
        return b;
    });
    return resume(booking);
}

BookingResponse resume(Booking booking) {
    Payment payment = booking.payment();
    if (payment.providerId() == null) {
        PaymentIntent intent = stripe.createPaymentIntent(
                booking.total(), CaptureMethod.MANUAL,
                Map.of("bookingId", booking.id()),
                "create-" + booking.id());           // 3a: on failure, reject "temporarily unavailable"
        payment.setProviderId(intent.id());
    }
    return new BookingResponse(booking.id(), stripe.clientSecret(payment));
}
```

### Handle a Stripe webhook

`POST /webhooks/stripe`

```java
HttpStatus onStripeWebhook(String rawBody, String signatureHeader) {
    StripeEvent event = stripe.verifyAndParse(rawBody, signatureHeader);   // 6b: 400 if invalid

    inTransaction(() -> {
        PaymentEvent recorded = paymentEvents.insert(event.id(), event.type()); // unique violation = duplicate, 6a
        Payment payment = payments.findByProviderId(event.paymentIntentId()).orElse(null);
        if (payment == null) {
            return;                                  // 6d
        }
        recorded.setPayment(payment);
        switch (event.type()) {
            case "payment_intent.amount_capturable_updated" -> markAuthorized(payment);
            case "payment_intent.payment_failed" ->
                    payment.setLastFailureReason(event.failureReason()); // 4a: stays REQUIRES_PAYMENT
        }
        recorded.setProcessedAt(now());
    });
    return HttpStatus.OK;                            // also returned for duplicates
}

// Also called by expireUnpaidBookings when a webhook was missed (4c).
void markAuthorized(Payment payment) {
    Booking booking = payment.booking();
    if (payment.transition(REQUIRES_PAYMENT, AUTHORIZED)
            && booking.transition(PENDING_PAYMENT, CONFIRMING)) {
        jobs.schedule(confirmWithSupplier(booking.id()));     // same transaction
    } else if (booking.status() == EXPIRED || booking.status() == FAILED) {
        stripe.cancelPaymentIntent(payment.providerId());     // 6c: void the late authorization
        payment.transitionTo(VOIDED);
    }
}
```

### Confirm with the supplier

A database-backed job.

```java
void confirmWithSupplier(UUID bookingId) {
    Booking booking = bookings.get(bookingId);
    if (booking.status() != CONFIRMING || !booking.takeSupplierLease()) {
        return;                                      // BR 8
    }
    if (booking.supplierOrderId() == null) {
        Optional<Order> order = findOrCreateOrder(booking);
        if (order.isEmpty()) {
            return;                                  // retry scheduled, failed or escalated
        }
        inTransaction(() -> booking.recordSupplierOrder(order.get().id(), order.get().bookingReference()));
    }
    capture(booking);
}

Optional<Order> findOrCreateOrder(Booking booking) {
    if (booking.supplierOutcomeUnknown()) {          // 7d: did an earlier attempt book it?
        Optional<Order> earlier = duffel.listRecentOrders().stream()
                .filter(o -> o.offerId().equals(booking.offerId())
                        && booking.id().toString().equals(o.metadata().get("bookingId")))
                .filter(o -> o.paidAt() != null)
                .findFirst();
        if (earlier.isPresent()) {
            return earlier;
        }
    }

    PaymentIntent intent = stripe.getPaymentIntent(booking.payment().providerId());
    if (intent.status() != REQUIRES_CAPTURE || !intent.amountCapturable().equals(booking.total())) {
        booking.payment().transition(AUTHORIZED, FAILED);
        booking.fail("payment not capturable");      // 7a
        return Optional.empty();
    }

    try {
        Order order = duffel.createOrder(OrderType.INSTANT, booking.offerId(), booking.passengers(),
                List.of(Payment.balance(booking.total())),
                Map.of("bookingId", booking.id()));
        if (order.paidAt() == null) {
            throw new UnknownOutcomeException();     // 8a
        }
        return Optional.of(order);
    } catch (DuffelRejectedException e) {
        if (booking.supplierOutcomeUnknown()) {      // the first attempt may have booked the offer
            booking.needsAttention("rejected after an unknown attempt: " + e.reason());
            return Optional.empty();
        }
        stripe.cancelPaymentIntent(booking.payment().providerId());      // 7b: void
        booking.payment().transition(AUTHORIZED, VOIDED);
        booking.fail(e.reason());
        if (e.reason() == INSUFFICIENT_BALANCE) {
            alertAdmin(booking);                     // 7c
        }
        return Optional.empty();
    } catch (TimeoutException | UnknownOutcomeException e) {
        booking.setSupplierOutcomeUnknown(true);     // 7d
        if (Duration.between(booking.supplierFirstAttemptAt(), now()).toHours() >= 6) {
            booking.needsAttention("supplier outcome unknown for 6 hours");
        } else {
            jobs.scheduleWithBackoff(confirmWithSupplier(booking.id()));
        }
        return Optional.empty();
    }
}
```

### Capture, or compensate

```java
void capture(Booking booking) {
    String intentId = booking.payment().providerId();
    try {
        stripe.capturePaymentIntent(intentId, "capture-" + booking.id());
    } catch (TimeoutException | StripeUnknownException e) {         // 9a: read before acting
        PaymentIntent intent = stripe.getPaymentIntent(intentId);
        if (intent.status() == REQUIRES_CAPTURE) {
            jobs.scheduleLater(confirmWithSupplier(booking.id()));
            return;
        }
        if (intent.status() != SUCCEEDED) {
            compensate(booking);
            return;
        }
    } catch (CaptureRejectedException e) {
        compensate(booking);
        return;
    }
    booking.payment().transition(AUTHORIZED, CAPTURED);
    booking.confirm();                               // CONFIRMING -> CONFIRMED
}

void compensate(Booking booking) {                   // 9b
    CancellationQuote quote = duffel.createOrderCancellation(booking.supplierOrderId());
    if (quote.refundTo() == BALANCE && quote.refundAmount().equals(booking.total())) {
        duffel.confirmOrderCancellation(quote.id());
        booking.payment().transition(AUTHORIZED, FAILED);
        booking.fail("capture rejected");
    } else {
        booking.needsAttention("capture rejected; cancellation quote " + quote.id());
    }
}
```

### Scheduled jobs

```java
@Scheduled(every = "1m")
void expireUnpaidBookings() {
    for (Booking booking : bookings.pendingPaymentWithWindowEndedBefore(now())) {
        String intentId = booking.payment().providerId();
        if (intentId != null && stripe.getPaymentIntent(intentId).status() == REQUIRES_CAPTURE) {
            markAuthorized(booking.payment());       // 4c: missed webhook
            continue;
        }
        if (booking.transition(PENDING_PAYMENT, EXPIRED)) {        // claim first, then touch Stripe
            booking.payment().transition(REQUIRES_PAYMENT, CANCELLED);
            if (intentId != null) {
                stripe.cancelPaymentIntent(intentId);               // retried until it succeeds
            }
        }
    }
}

@Scheduled(every = "5m")
void resumeStuckConfirmations() {
    for (Booking booking : bookings.confirmingWithLapsedLeaseAndNoJob()) {
        jobs.schedule(confirmWithSupplier(booking.id()));
    }
}
```

# Notes

1. **Alternative not taken: Duffel Payments.** Duffel can collect the traveller's card itself: its payment component tokenizes the card and runs 3-D Secure, and the order is paid with that card instead of Safar's balance. Safar would only store the outcome: no gateway account, no authorize/capture/void and no webhook handling of its own. It is much less to build, and that is why it was not chosen: designing payment handling is part of this project's goal.
2. **Later extension: hold orders.** Some airlines let Duffel create a `hold` order that reserves seats and guarantees the price until `payment_required_by`, paid later with `POST /air/payments`. It would allow "reserve now, pay later", but needs an `instant` fallback for airlines without holds and a job to release lapsed holds.
3. **Later use-cases:** cancelling a booking and refunding the traveller (including Duffel airline credits), and paying for hotel stays. Exception 9b uses Duffel's cancellation only as an internal compensation step; whether a cancellation refunds in full, to the balance or as airline credits depends on the airline, which is why anything short of a full balance refund goes to a person.
4. **Out of scope:** Safar's markup or service fee (the traveller pays exactly the offer total), currency conversion, saved cards, and partial payments.
5. **Open, to settle when planning:** whether Duffel refuses a second order for an offer that is already booked (if so, that is the real double-booking guard, and 7d's recovery becomes simpler); which list-orders filters narrow the recovery search; whether Duffel exposes the balance so step 2 can fail fast instead of relying on 7c; and what happens when the offer currency differs from the balance currency.
6. **Authorization lifetime.** A Stripe card authorization stays capturable for about 7 days, but only about 5 for some Visa transactions. The 6-hour cap in 7d keeps every capture well inside that.
7. **The 2-minute margin** in BR 5 is a starting value, to be tuned once real Duffel order latency is measured.
