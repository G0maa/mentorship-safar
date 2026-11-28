# ERD

The data model. Keep the diagram inline as Mermaid so it diffs in pull requests.

_Owner: TODO · Last reviewed: TODO_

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

`TRAVELLER` is defined by the identity use-cases, which are not written yet. Stack and migrations are not chosen, so the tables are logical.

## Booking and payment

Introduced by [pay-for-booking](../use-cases/booking/pay-for-booking/pay-for-booking.md); "BR" refers to its business rules.

| Table | Column | Purpose |
| --- | --- | --- |
| `booking` | `idempotency_key` | Unique with `traveller_id`; replays return the same booking (BR 7). A partial unique index on `(traveller_id, offer_id)` over active statuses backs it up. |
| `booking` | `status` | See the booking [state machine](../use-cases/booking/pay-for-booking/pay-for-booking.md#state-machines). |
| `booking` | `offer_id`, `offer_expires_at`, `payment_window_ends_at` | The Duffel offer being booked, and the window derived from its expiry (BR 5). |
| `booking` | `total_amount`, `currency` | Price the traveller accepted, in minor units (BR 2, BR 11). |
| `booking` | `supplier_order_id`, `supplier_booking_reference` | Duffel order and airline booking reference, committed as soon as Duffel returns them, before capture. |
| `booking` | `supplier_lease_until` | Set to "now + a few minutes" by a worker that starts calling Duffel for this booking, in a conditional update that only succeeds while it is null or in the past. Other workers skip the booking until then, so only one calls Duffel at a time (BR 8). If the worker crashes, the lease lapses and the stuck-booking sweep picks the booking up again. |
| `booking` | `supplier_outcome_unknown`, `supplier_first_attempt_at` | Whether an earlier Duffel call had an unknown result, and when attempts started, for 7d's trust rule and 6-hour cap. |
| `booking`, `payment` | `version` | Optimistic lock so concurrent webhooks and jobs can't both transition (BR 4). |
| `payment` | `provider_payment_id` | Stripe PaymentIntent ID. Stripe idempotency keys are derived from `booking.id` (`create-…`, `capture-…`). |
| `payment` | `status` (see the payment [state machine](../use-cases/booking/pay-for-booking/pay-for-booking.md#state-machines)), `authorized_at`, `captured_at`, `voided_at` | Payment state machine and its audit trail. |
| `payment_event` | `provider_event_id` (unique) | Deduplicates webhooks (BR 4) and records every event received; `processed_at` is set once handled. |

Deliberately **not** stored:

- **Card details**: they never reach Safar (BR 10).
- **Passport and identity-document numbers**: sent to Duffel when the order is created and kept there; Safar keeps only what it shows on the booking.
- **The Duffel balance payment**: it is part of the Duffel order, which Safar references by `supplier_order_id`.

