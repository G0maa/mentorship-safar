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

Introduced by [pay-for-booking](../use-cases/booking/pay-for-booking/pay-for-booking.md). `TRAVELLER` is defined by the identity use-cases, which are not written yet.
