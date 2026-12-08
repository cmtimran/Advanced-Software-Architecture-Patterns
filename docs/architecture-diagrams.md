# E-Commerce System — Architecture Diagrams

This document provides the official visual architecture models referenced by [SRS v3.0](../Software%20Requirements%20Specification.md) (Appendix B), [Architecture Rationale](./architecture-rationale.md), and [ADR-001](../adrs/ADR-001.md) through [ADR-008](../adrs/ADR-008.md).

---

## 1. C4 Level 1 — System Context Diagram

![C4 System Context Diagram](../images/c4-system-context.svg)

```mermaid
flowchart TD
    Guest["Guest Customer"] -->|"HTTPS (Browse/Search)"| System
    Customer["Registered Customer (CUSTOMER)"] -->|"HTTPS + JWT (Cart/Checkout/Track)"| System
    Admin["Administrator (ADMIN)"] -->|"HTTPS + JWT + MFA (Admin Portal)"| System
    Support["Customer Support (SUPPORT)"] -->|"HTTPS + JWT (Order Assistance)"| System
    Operator["System Operator (OPERATOR)"] -->|"HTTPS + JWT (Monitoring & Recovery)"| System

    System["E-Commerce Platform\n(API Gateway/BFF + 11 Microservices + Apache Kafka)"]

    System <-->|"HTTPS API & Signed Webhooks"| PayExt["External Payment Provider"]
    System <-->|"Carrier API & Tracking Webhooks"| ShipExt["External Shipping Provider"]
    System -->|"Async Email / SMS"| NotifyExt["Notification Providers"]
    System -->|"Pre-signed Media / WORM / KMS"| CloudExt["Object Storage, CDN & KMS"]
```

---

## 2. C4 Level 2 — Container & Microservices Architecture

![C4 Container Architecture Diagram](../images/c4-container-architecture.svg)

```mermaid
flowchart TB
    subgraph Clients ["Client Interfaces & External Callbacks"]
        Storefront["Customer Storefront (Web/Mobile)"]
        AdminUI["Administration Portal (MFA)"]
        Webhooks["External Provider Webhooks"]
    end

    GW["API Gateway / BFF\n(TLS 1.3 • Local JWKS JWT • Coarse RBAC • Redis Rate Limit • Idempotency-Key)"]

    Storefront -->|HTTPS| GW
    AdminUI -->|HTTPS| GW
    Webhooks -->|"Signed HTTPS"| GW

    subgraph StorefrontCore ["Identity & Storefront Core"]
        UserSvc["User & Authentication Service\n(PostgreSQL + KMS)"]
        CatalogSvc["Product Catalog Service\n(PostgreSQL + OpenSearch + Redis + S3/CDN)"]
        CartSvc["Shopping Cart Service\n(Redis + PostgreSQL Backup)"]
        PromoSvc["Promotion Service\n(PostgreSQL + Outbox)"]
    end

    subgraph TransactionCore ["Commerce Transaction Core (Strict ACID)"]
        OrderSvc["Order Management Service\n(Saga Orchestrator • PostgreSQL + Outbox)"]
        InvSvc["Inventory Service\n(TTL Reservations • PostgreSQL + Outbox)"]
        PaySvc["Payment Service\n(Provider Isolation • PostgreSQL + Outbox)"]
    end

    subgraph PlatformAsync ["Post-Order & Platform Async"]
        ShipSvc["Shipping Service\n(PostgreSQL + Outbox)"]
        NotifSvc["Notification Service\n(PostgreSQL)"]
        AuditSvc["Audit Service\n(Immutable WORM PG + S3 Lock)"]
        ReportSvc["Reporting & Analytics Service\n(ClickHouse / OLAP Store)"]
    end

    Kafka["Apache Kafka + Schema Registry\n(Partitioned by orderId / productId • Retry & DLT • mTLS & ACLs)"]

    GW --> UserSvc
    GW --> CatalogSvc
    GW --> CartSvc
    GW --> OrderSvc
    GW --> PaySvc
    GW --> ShipSvc
    GW --> AuditSvc
    GW --> ReportSvc

    OrderSvc -->|"mTLS Sync (Circuit Breaker)\nONLY after Reserved"| PaySvc

    StorefrontCore <-->|Events| Kafka
    TransactionCore <-->|"Outbox CDC & Consumers"| Kafka
    PlatformAsync <-->|Events| Kafka
```

---

## 3. Orchestrated Order Saga & Compensation Sequence (ADR-005)

![Orchestrated Order Saga Flow](../images/order-saga-flow.svg)

```mermaid
sequenceDiagram
    autonumber
    participant Client as Storefront & API Gateway
    participant Order as Order Management (Orchestrator)
    participant Inv as Inventory Service
    participant Promo as Promotion Service
    participant Pay as Payment Service & Provider
    participant Ship as Shipping & Cart Services
    participant Obs as Notify, Audit & Reporting

    Client->>Order: POST /checkout (JWT + Idempotency-Key)
    Note over Order: Validate live price snapshot (BR-3)<br/>Create PENDING order + Outbox
    Order-->>Inv: InventoryReservationRequested (Kafka)
    opt Coupon Applied
        Order-->>Promo: PromotionRedemptionRequested (Kafka)
        Promo-->>Order: PromotionReserved (Outbox)
    end
    Inv-->>Order: InventoryReserved (TTL locked, Outbox)

    Note over Order: Transition to AWAITING_PAYMENT
    Order->>Pay: Initiate Payment (mTLS, Circuit Breaker, Idempotency Key)
    Pay-->>Client: Hosted Checkout Session URL
    Client->>Pay: Customer completes payment on Provider page
    Pay-->>Order: Signed Webhook Verified -> PaymentSucceeded (Outbox)

    alt Happy Path (Order in AWAITING_PAYMENT)
        Note over Order: OCC version check -> CONFIRMED
        Order-->>Inv: OrderConfirmed -> Commit Stock
        Order-->>Ship: OrderConfirmed -> Create Shipment & Clear Cart
        Order-->>Obs: OrderConfirmed -> Email, Immutable Audit & OLAP
    else Payment Failed
        Pay-->>Order: PaymentFailed (Outbox)
        Note over Order: Transition to CANCELLATION_PENDING
        Order-->>Inv: InventoryReleaseRequested
        Order-->>Promo: PromotionReleaseRequested
        Inv-->>Order: InventoryReservationReleased -> CANCELLED
    else Edge Case: Late Webhook After Reservation Expiry
        Pay-->>Order: PaymentSucceeded (arrives when Order is already CANCELLED)
        Note over Order: Reject oversell!
        Order-->>Pay: LatePaymentRefundRequested (Auto-Refund)
        Pay-->>Order: RefundCompleted (or RefundFailed -> COMPENSATION_REQUIRED)
    end
```

---

## 4. Unified Domain Lifecycle State Models (SRS v3.2, ADR-004 & ADR-005)

![Unified Domain Lifecycle State Models](../images/system-lifecycles.svg)

### 4.1 Canonical 10-State Order State Machine (ADR-005)

```mermaid
stateDiagram-v2
    [*] --> PENDING : Checkout Accepted (Price Locked)
    PENDING --> AWAITING_PAYMENT : Inventory & Promotion Reserved
    PENDING --> CANCELLATION_PENDING : Partial Reservation Failed
    PENDING --> CANCELLED : Reservation Failed (Nothing Reserved)

    AWAITING_PAYMENT --> CONFIRMED : Verified PaymentSucceeded / Authorized
    AWAITING_PAYMENT --> CANCELLATION_PENDING : PaymentFailed / Reservation Expired / Cancelled

    CONFIRMED --> PROCESSING : ShipmentCreated
    CONFIRMED --> CANCELLATION_PENDING : Post-Confirm Cancellation Requested

    PROCESSING --> SHIPPED : ShipmentDispatched
    PROCESSING --> CANCELLATION_PENDING : Pre-Dispatch Cancellation

    SHIPPED --> DELIVERED : ShipmentDelivered
    DELIVERED --> COMPLETED : Settlement / Return Window Closed
    COMPLETED --> [*]

    CANCELLATION_PENDING --> CANCELLED : All Compensations Completed
    CANCELLATION_PENDING --> COMPENSATION_REQUIRED : Compensation Retries Exhausted

    CANCELLED --> COMPENSATION_REQUIRED : Late Payment Auto-Refund Failed
    COMPENSATION_REQUIRED --> CANCELLED : Audited Operator Recovery
    COMPENSATION_REQUIRED --> CONFIRMED : Audited Operator Recovery
```

### 4.2 Payment & Refund Lifecycle State Machine (ADR-004)

```mermaid
stateDiagram-v2
    [*] --> CREATED : Initiate Payment (Idempotency Key)
    CREATED --> PENDING : Provider Session Created
    PENDING --> AUTHORIZED : Provider Authorized (2-Step Capture)
    PENDING --> SUCCEEDED : Signed Webhook Confirmed
    PENDING --> FAILED : Declined / Expired
    PENDING --> CANCELLED : Customer Cancelled

    AUTHORIZED --> SUCCEEDED : Capture Confirmed
    AUTHORIZED --> VOIDED : Auth Voided (Order Cancelled)

    SUCCEEDED --> PARTIALLY_REFUNDED : Partial Refund Completed
    SUCCEEDED --> REFUNDED : Full / Late-Webhook Auto-Refund
    PARTIALLY_REFUNDED --> REFUNDED : Remaining Refund Completed
```

### 4.3 Inventory Reservation Lifecycle State Machine (ADR-005)

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE : Initial Sellable Stock
    AVAILABLE --> RESERVED : Atomic Reservation (available >= qty, 15m TTL)
    RESERVED --> COMMITTED : OrderConfirmed (Permanent Stock Deduction)
    RESERVED --> RELEASED : PaymentFailed / Order Cancelled
    RESERVED --> EXPIRED : 15m TTL Sweep (Unpaid Order)
    RELEASED --> AVAILABLE : Stock Returned to Sellable Pool
    EXPIRED --> AVAILABLE : Stock Returned to Sellable Pool
```

### 4.4 Shipment & Promotion Quota Lifecycles (ADR-003 & ADR-005)

```mermaid
stateDiagram-v2
    [*] --> CREATED : OrderConfirmed Received
    CREATED --> DISPATCHED : Carrier Pickup (ShipmentDispatched)
    DISPATCHED --> DELIVERED : Carrier Signed Webhook (ShipmentDelivered)
    DISPATCHED --> DELIVERY_FAILED : Carrier Exception / Return
    DELIVERED --> [*]
```

---

## 5. Phased Deployment Roadmap (ADR-001 Section 2.1)

To avoid premature operational overhead for a small engineering team (SRS Section 2.5), strict logical service boundaries and isolated schemas are enforced from Day 1 while physical deployment scales in two phases:

```mermaid
flowchart LR
    subgraph Phase1 ["Phase 1: Initial Launch (4 Deployable Units, Isolated Schemas)"]
        U1["Unit 1: API Gateway + User & Auth"]
        U2["Unit 2: Catalog + Cart + Promotion"]
        U3["Unit 3: Order + Inventory + Payment"]
        U4["Unit 4: Shipping + Notify + Audit + Reporting"]
    end

    subgraph Phase2 ["Phase 2: Scale-Out Target (11 Independent Microservices)"]
        S1["User & Auth"]
        S2["Product Catalog + CQRS"]
        S3["Shopping Cart"]
        S4["Promotion"]
        S5["Order Management"]
        S6["Inventory"]
        S7["Payment"]
        S8["Shipping"]
        S9["Notification"]
        S10["Audit (WORM)"]
        S11["Reporting & Analytics (OLAP)"]
    end

    Phase1 -->|"Extract by Traffic & Team Growth"| Phase2
```

---

## 6. Hybrid Event-Driven Architecture (Mediator + Broker Topology)

![Hybrid Event-Driven Kafka Architecture](../images/event-driven-kafka-architecture.svg)

---

## 7. Multi-Layer Caching & Polyglot Data Architecture (ADR-007)

![Multi-Layer Caching and Polyglot Data Architecture](../images/caching-and-data-architecture.svg)

---

## 8. End-to-End Architecture & Technology Stack Blueprint

![End-to-End Architecture and Technology Stack Blueprint](../images/tech-stack-blueprint.svg)
