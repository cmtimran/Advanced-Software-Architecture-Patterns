---
title: "Software Requirements Specification — E-Commerce System"
---

# Software Requirements Specification (SRS)
### E-Commerce System — Distributed Architecture Baseline

> **Version:** 3.3 &nbsp;|&nbsp; **Standard:** ISO/IEC/IEEE 29148:2018 &nbsp;|&nbsp; **Date:** 08-12-2026  
> **Authors:** Lin Huaqian (`I1GQCU`), Hossain Md Imran (`M07JVN`), Mammadov Yusif (`OFH5KL`)  
> **Institution:** University of Debrecen — *Advanced Software Architecture Patterns*

### Quick Navigation
[1. Introduction](#1-introduction) · [2. System Overview & RBAC](#2-system-overview--rbac) · [3. External Interfaces](#3-external-interfaces) · [4. Functional Requirements](#4-functional-requirements) · [5. Quality Attributes & Business Rules](#5-quality-attributes--business-rules) · [6. Data, Privacy & Verification](#6-data-privacy--verification) · [Appendices (Glossary, Models, TBDs, RTM)](#appendix-a-glossary)

### List of Figures
*(Click any figure or its **Open Full-Page Vector View ↗** link to open the standalone infinite-zoom vector SVG with safe margins.)*

| Figure | Title | Section |
|---|---|---|
| **Figure 1** | C4 Level 1 — System Context Diagram | [Section 2.1](#21-architecture-context) |
| **Figure 2** | Actor Use Case & Role-Based Access Control (RBAC) Overview | [Section 2.2](#22-actors--role-based-access-control-rbac) |
| **Figure 3** | C4 Level 2 — Container & Microservices Architecture | [Section 3.2](#32-software--communication-interfaces) |
| **Figure 4** | End-to-End Architecture & 7-Layer Technology Stack Blueprint | [Section 3.2](#32-software--communication-interfaces) |
| **Figure 5** | End-to-End Checkout, Payment, Inventory, Refund & Security Flow | [Section 4.3](#43-shopping-cart--price-validated-checkout) |
| **Figure 6** | Orchestrated Order Saga & Compensation Flow | [Section 4.4](#44-order-management--saga-orchestration) |
| **Figure 7** | Payment Security, Signed Webhooks, Reconciliation & Refund Ledger | [Section 4.5](#45-payment-processing--webhook-protection) |
| **Figure 8** | Flash-Sale Inventory Concurrency & Zero-Oversell Architecture | [Section 4.6](#46-inventory-management) |
| **Figure 9** | Multi-Layer Caching & Never-Cache ACID Architecture | [Section 5.1](#51-measurable-quality-attribute-scenarios-proposed-baseline) |
| **Figure 10** | Zero-Trust AuthN, Local JWKS, RBAC, IDOR & Privacy Architecture | [Section 5.2](#52-additional-non-functional-requirements) |
| **Figure 11** | CI/CD Quality Gates, OpenTelemetry Observability & Disaster Recovery | [Section 6.2](#62-verification--validation-matrix-isoiecieee-29148) |
| **Figure 12** | Hybrid Event-Driven Architecture (Apache Kafka + Outbox) | [Appendix B.1](#b1-hybrid-event-driven-architecture) |
| **Figure 13** | Simplified Bounded-Context Domain ERD (Database-per-Service) | [Appendix B.2](#b2-simplified-bounded-context-domain-erd) |
| **Figure 14** | Unified Domain Lifecycle State Models (Order, Payment, Stock, Promo, Shipping) | [Appendix B.3](#b3-unified-domain-lifecycle-state-models-adr-004--adr-005) |

---

## Revision History

| Version | Date | Summary |
|---:|---|---|
| 1.0 | 15-10-2026 | Initial SRS draft |
| 2.0 | 03-12-2026 | Aligned 11 microservices, Database-per-Service, CQRS, and 10-state Order Machine with ADR-001–ADR-007 |
| 3.0 | 03-12-2026 | Upgraded to ISO/IEC/IEEE 29148:2018 (RBAC Matrix, QAS, Verification Plan, ERD, RTM, ADR-008) |
| 3.1 | 03-12-2026 | Streamlined layout, compact scannable tables, simplified domain ERD, and improved visual clarity |
| 3.2 | 03-12-2026 | Added formal List of Figures and distributed 10 clean architectural figures across matching SRS sections |
| 3.3 | 08-12-2026 | Upgraded all 14 SRS figures to unified zoom-safe Light vector SVGs (adding end-to-end Checkout/Refund/Security, Payment Reconciliation, Flash-Sale Concurrency, RBAC Actors, Bounded-Context ERD & CI/CD Observability) with full-page vector links |

---

# 1. Introduction

## 1.1 Purpose
This document specifies the functional, non-functional, security, and verification requirements for an **E-Commerce System** following **ISO/IEC/IEEE 29148:2018**. Customers can browse, search, manage carts, apply promotions, pay securely, and track orders; staff can manage products, prices, inventory, orders, immutable audit logs, and operational analytics.

## 1.2 Scope & Prioritization (MoSCoW)

- **Normative Verbs:** **shall** = mandatory; **should** = recommended; **may** = optional.
- **MoSCoW:** **M** = Must (MVP) · **S** = Should (Phase 1/1.5) · **C** = Could (Phase 2+) · **W** = Won't (Out of Scope).

| Release Phase | Included / Excluded Scope |
|---|---|
| **Phase 1 — MVP (Must)** | Storefront & Admin Portal, OIDC/JWT + 4-role RBAC, Product Catalog (search, filter, base prices, CDN media), Shopping Cart, Price-Snapshot Checkout, Orchestrated Order Saga, External Payment (signed webhooks + auto-refund), Oversell-Proof Inventory, Immutable Audit Logs |
| **Phase 1.5 — Extended (Should)** | Promotions & Coupon Quota Rollback, Shipping Carrier Tracking, Async Email/SMS Notifications, OLAP BI Reports, Account Recovery |
| **Phase 2+ — Backlog (Could)** | Reviews, wishlists, recommendations, loyalty points (`TBD-15`), multi-currency (`TBD-5`), guest checkout (`TBD-14`) |
| **Out of Scope (Won't)** | Physical POS terminals, warehouse barcode hardware, in-house card vaulting, multi-vendor marketplace, crypto payments |

## 1.3 Related Architecture Documents

| Document | Purpose |
|---|---|
| [ADR-001](./adrs/ADR-001.md) – [ADR-008](./adrs/ADR-008.md) | Accepted architectural decisions (Microservices, Kafka EDA, Boundaries, Payment, Saga, Security, DB/Cache, Observability) |
| [Architecture Rationale](./docs/architecture-rationale.md) | Pattern trade-off matrix, Polyglot DB selection, and 4-layer caching strategy |
| [API & Event Contracts](./docs/api-and-event-contracts.md) | REST JSON envelopes, endpoint catalog, and Kafka topic specifications |
| [Architecture Diagrams](./docs/architecture-diagrams.md) | Full C4 Context, C4 Container, Hybrid EDA, Caching, and Order Saga diagrams |

---

# 2. System Overview & RBAC

## 2.1 Architecture Context
The system uses a **Hybrid Microservices + Event-Driven (Mediator & Broker) + CQRS** architecture:
- **Edge Layer:** Single **API Gateway / BFF** handling TLS 1.3, local JWKS JWT validation, rate limiting, and `Idempotency-Key` enforcement ([ADR-006](./adrs/ADR-006.md)).
- **11 Logical Services (Database-per-Service):** `User & Auth`, `Product Catalog`, `Shopping Cart`, `Order Management`, `Payment`, `Inventory`, `Promotion`, `Shipping`, `Notification`, `Audit` (WORM), and `Reporting & Analytics` (OLAP) — rolled out in **Phase 1 (4 deployable units, isolated schemas) → Phase 2 (11 services)** ([ADR-001](./adrs/ADR-001.md), [ADR-003](./adrs/ADR-003.md)).
- **Event & Data Backbone:** **Apache Kafka + Schema Registry** with mandatory Transactional Outbox, **PostgreSQL 16+** (ACID core), **OpenSearch + Redis 7+** (sub-2s CQRS reads), and **OpenTelemetry** observability ([ADR-002](./adrs/ADR-002.md), [ADR-007](./adrs/ADR-007.md), [ADR-008](./adrs/ADR-008.md)).

<p align="center">
  <a href="./images/c4-system-context.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/c4-system-context.svg" alt="Figure 1: C4 Level 1 — System Context Diagram" width="100%" />
  </a>
  <br />
  <em>Figure 1: C4 Level 1 — System Context showing all five user roles, the E-Commerce Platform, and external providers — <a href="./images/c4-system-context.svg">Open Full-Page Vector View ↗</a></em>
</p>

## 2.2 Actors & Role-Based Access Control (RBAC)

<p align="center">
  <a href="./images/rbac-actors-overview.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/rbac-actors-overview.svg" alt="Figure 2: Actor Use Case & Role-Based Access Control (RBAC) Overview" width="100%" />
  </a>
  <br />
  <em>Figure 2: Actor Use Case &amp; RBAC Overview across Storefront, Administration Portal, and SRE Operations with Zero-Trust guardrails — <a href="./images/rbac-actors-overview.svg">Open Full-Page Vector View ↗</a></em>
</p>

| Capability | Guest | Customer | Support | Admin | Operator |
|---|:---:|:---:|:---:|:---:|:---:|
| Browse & Search Catalog | ✅ | ✅ | ✅ | ✅ | ✅ |
| Manage Shopping Cart | Session | Own | — | — | — |
| Checkout & Online Payment | *TBD-14* | Own | — | — | — |
| View / Cancel Orders | — | Own (IDOR) | Read-Only | Full | — |
| Manage Products, Prices, Stock, Promos | — | — | — | ✅ | — |
| Issue Manual Refunds | — | — | Request | ✅ | — |
| Search Audit Logs *(Immutable — No Edit/Delete)* | — | — | Limited | Read | Read |
| View Sales / BI Reports | — | — | — | ✅ | Metrics |
| Replay Kafka DLT / Recover Stuck Sagas | — | — | — | — | ✅ |

## 2.3 Key Constraints & Assumptions
- **Constraints:** Mobile-responsive storefront; zero raw PAN/CVV stored internally; checkout/stock/payment always bypass caches (**Never-Cache Zone**); phased deployment avoids small-team over-engineering.
- **Assumptions:** Modern web browsers; MFA enabled for staff portals; business stakeholders finalize tax, currency, return, and commercial provider contracts (`TBD-3`–`TBD-6`).

---

# 3. External Interfaces

## 3.1 User Interfaces
- **Customer Storefront (`/api/v1/storefront/*`):** Responsive browsing, search, filter, sort, product details (CDN images, base price, discounts, stock badge), cart, itemized checkout, provider-hosted payment, and order tracking.
- **Administration Portal (`/api/v1/admin/*`, MFA):** Product/category/price/media publishing, audited stock adjustments, promotions, order management, refunds, read-only audit search, and BI dashboards.

## 3.2 Software & Communication Interfaces

| Interface | Protocol / Security | Responsibility |
|---|---|---|
| **API Gateway / BFF** | HTTPS (TLS 1.3), JWKS JWT | Single external entry, coarse RBAC, Redis rate limit, `Idempotency-Key` |
| **Internal Microservices** | mTLS + Circuit Breaker | Synchronous internal lookups & payment initiation (never exposed publicly) |
| **Apache Kafka** | mTLS + Topic ACLs | Partitioned event streaming (`orderId`/`productId`), Schema Registry, Retry & DLT |
| **Polyglot Data Stores** | Private Subnets + Encryption | PostgreSQL 16+, Redis 7+, OpenSearch, S3+CDN, WORM Audit, ClickHouse OLAP |
| **Payment & Shipping APIs** | HTTPS + Signed Webhooks | External checkout/refunds & carrier tracking (HMAC + 5-min replay check) |
| **Observability** | OpenTelemetry | Structured JSON logs (zero PII), distributed traces, RED/USE/Saga metrics |

*(Exact JSON envelopes, endpoints, and Kafka topic schemas are specified in [API & Event Contracts](./docs/api-and-event-contracts.md).)*

<p align="center">
  <a href="./images/c4-container-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/c4-container-architecture.svg" alt="Figure 3: C4 Level 2 — Container & Microservices Architecture" width="100%" />
  </a>
  <br />
  <em>Figure 3: C4 Level 2 — Container &amp; Microservices Architecture illustrating API Gateway ingress, 11 logical services, isolated databases, and Kafka event backbone — <a href="./images/c4-container-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

<p align="center">
  <a href="./images/tech-stack-blueprint.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/tech-stack-blueprint.svg" alt="Figure 4: End-to-End Architecture & 7-Layer Technology Stack Blueprint" width="100%" />
  </a>
  <br />
  <em>Figure 4: End-to-End 7-Layer Production Technology Stack aligned with ADR-001 through ADR-008 — <a href="./images/tech-stack-blueprint.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

# 4. Functional Requirements

## 4.1 Authentication & Access Control
*Owner: `User & Authentication Service` + `API Gateway` · Refs: [ADR-003](./adrs/ADR-003.md), [ADR-006](./adrs/ADR-006.md)*

| ID | Requirement | Priority & Acceptance Target |
|---|---|---|
| **FR-1.1** | Visitors shall register customer accounts with required fields. | **M** · Argon2id hash; `201 Created` / `409` on duplicate |
| **FR-1.2** | Registered users shall sign in and sign out securely. | **M** · 15m `RS256`/`EdDSA` JWT + rotating `HttpOnly` refresh cookie |
| **FR-1.3** | The system shall enforce RBAC (`CUSTOMER`, `SUPPORT`, `ADMIN`, `OPERATOR`). | **M** · Local JWKS validation matches Section 2.2 RBAC Matrix |
| **FR-1.4** | Unauthorized users shall be blocked from administrative functions. | **M** · `401`/`403` at API Gateway + immutable audit event |
| **FR-1.5** | Customers shall view and update only their own profile data. | **M** · Scoped to `jwt.sub`; cross-user access returns `403` |
| **FR-1.6** | Account fields shall be validated with clear error responses. | **M** · Standard `400`/`422` JSON error envelope |
| **FR-1.7** | Authentication and access events shall be recorded for audit. | **M** · Local WAL buffer guarantees failed-login delivery to Audit |
| **FR-1.8** | The system shall provide account recovery when enabled. | **S** · Single-use expiring token revokes prior refresh sessions |

## 4.2 Product Catalog & Search
*Owner: `Product Catalog Service` (PostgreSQL + OpenSearch + Redis + S3/CDN) · Refs: [ADR-003](./adrs/ADR-003.md), [ADR-007](./adrs/ADR-007.md)*

| ID | Requirement | Priority & Acceptance Target |
|---|---|---|
| **FR-2.1** | Customers shall view only published products. | **M** · Draft/archived items excluded from storefront APIs |
| **FR-2.2** | Customers shall browse products by category. | **M** · Served from Redis/OpenSearch with cursor pagination |
| **FR-2.3** | Customers shall search products by name, description, or attributes. | **M** · OpenSearch full-text search with typo tolerance (`< 100ms` p95) |
| **FR-2.4** | Customers shall filter and sort product listings. | **M** · Filter by category, price, stock; sort by price/relevance/newest |
| **FR-2.5** | Product pages shall display description, CDN images, base price, discounts, and stock badge. | **M** · Single CQRS read query — zero sync calls to Inventory/Promo |
| **FR-2.6** | `ADMIN` users shall create, edit, publish, unpublish, and archive products. | **M** · PostgreSQL + Outbox syncs OpenSearch & invalidates Redis (`≤ 2s`) |
| **FR-2.7** | `ADMIN` users shall create and manage product categories. | **M** · Validates hierarchy integrity and invalidates cache |
| **FR-2.8** | Required product fields and uploaded media shall be validated before publication. | **M** · Blocks missing base price/title; checks MIME, size & malware |
| **FR-2.9** | Product, base-price, and category edits shall be audited. | **M** · Emits actor ID, timestamp, and change diff to Audit |

## 4.3 Shopping Cart & Price-Validated Checkout
*Owners: `Shopping Cart Service` & `Order Management Service` · Refs: [ADR-003](./adrs/ADR-003.md), [ADR-005](./adrs/ADR-005.md), [ADR-007](./adrs/ADR-007.md)*

| ID | Requirement | Priority & Acceptance Target |
|---|---|---|
| **FR-3.1** | Customers shall add available products to the shopping cart. | **M** · Stored in Redis `HASH` (`< 50ms`); rejects unpublished items |
| **FR-3.2** | Customers shall update item quantities or remove cart items. | **M** · Rejects `qty ≤ 0`; handles empty cart cleanly |
| **FR-3.3** | Cart shall show items, quantities, unit prices, and subtotal. | **M** · Consistent with Catalog base prices |
| **FR-3.4** | Availability and quantity limits shall be validated at cart review and checkout. | **M** · Checkout enforces live Inventory check before confirmation |
| **FR-3.5** | Checkout shall itemize discounts, shipping, taxes, and final total. | **M** · Clear breakdown displayed prior to submission |
| **FR-3.6** | Customers shall review the order summary before submitting. | **M** · Explicit checkout confirmation required |
| **FR-3.7** | Required delivery details shall be collected for physical orders. | **M** · Address validation before order creation |
| **FR-3.8** | Invalid checkout fields shall be rejected before accepting an order. | **M** · Fails fast (`400`/`422`) without creating `PENDING` order |
| **FR-3.9** | Order submission shall return a clear success or failure outcome. | **M** · Returns `orderId`, status, and payment session URL or error code |
| **FR-3.10** | Registered customer carts should persist across visits. | **S** · Async PostgreSQL backup reloads cart on next sign-in |
| **FR-3.11** | Checkout shall verify live authoritative base prices to prevent price drift (BR-3). | **M** · Stale price returns `409 PRICE_DRIFT_DETECTED` with live prices |
| **FR-3.12** | Active cart shall be cleared idempotently upon `OrderConfirmed`. | **M** · Cart consumes `OrderConfirmed`; duplicate events are safe |

<p align="center">
  <a href="./images/checkout-to-fulfillment-flow.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/checkout-to-fulfillment-flow.svg" alt="Figure 5: End-to-End Checkout, Payment, Inventory, Refund & Security Flow" width="100%" />
  </a>
  <br />
  <em>Figure 5: Complete Gated Commerce Pipeline from Cart &amp; Price Lock through Atomic Reservation, Gated Payment, Fulfillment, Compensation &amp; Refund Governance — <a href="./images/checkout-to-fulfillment-flow.svg">Open Full-Page Vector View ↗</a></em>
</p>

## 4.4 Order Management & Saga Orchestration
*Owner: `Order Management Service` (PostgreSQL + Outbox) · Refs: [ADR-003](./adrs/ADR-003.md), [ADR-005](./adrs/ADR-005.md)*

| ID | Requirement | Priority & Acceptance Target |
|---|---|---|
| **FR-4.1** | Each accepted order shall receive a unique identifier. | **M** · Globally unique non-sequential ID (ULID/UUIDv7) |
| **FR-4.2** | Orders shall store immutable line snapshots, locked prices, totals, and timestamps. | **M** · Future Catalog edits never alter historical orders |
| **FR-4.3** | Confirmation shall be displayed only after verified confirmation (`CONFIRMED`). | **M** · UI clearly distinguishes `PENDING`/`AWAITING_PAYMENT` |
| **FR-4.4** | Registered customers shall view their order history. | **M** · Paginated list scoped to `jwt.sub` |
| **FR-4.5** | Customers shall view status and details of their own orders. | **M** · Reflects unified 10-state machine + shipment tracking |
| **FR-4.6** | Authorized staff (`ADMIN`, `SUPPORT`) shall search, filter, and view orders. | **M** · Filter by ID, status, date, customer per RBAC Matrix |
| **FR-4.7** | `ADMIN` staff shall update order status per allowed transitions only. | **M** · Invalid transition returns `409`; OCC `version` enforced |
| **FR-4.8** | Customers shall never view or modify another customer's orders (IDOR). | **M** · Cross-customer access returns `403` + security audit log |
| **FR-4.9** | Repeated checkout submissions shall not create duplicate orders. | **M** · `Idempotency-Key` returns original order cleanly |
| **FR-4.10** | All order transitions and Saga compensations shall be audited. | **M** · Emits old/new state and `correlationId` via Outbox |

<p align="center">
  <a href="./images/order-saga-flow.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/order-saga-flow.svg" alt="Figure 6: Orchestrated Order Saga & Compensation Flow" width="100%" />
  </a>
  <br />
  <em>Figure 6: Orchestrated Order Saga showing gated reservation-first checkout, post-confirmation fan-out, and automatic late-webhook refund compensation — <a href="./images/order-saga-flow.svg">Open Full-Page Vector View ↗</a></em>
</p>

## 4.5 Payment Processing & Webhook Protection
*Owner: `Payment Service` (PostgreSQL + Outbox + Provider Adapter) · Refs: [ADR-004](./adrs/ADR-004.md), [ADR-005](./adrs/ADR-005.md)*

| ID | Requirement | Priority & Acceptance Target |
|---|---|---|
| **FR-5.1** | Payment shall initiate via external provider **only after reservation succeeds**. | **M** · Triggered solely in `AWAITING_PAYMENT` state |
| **FR-5.2** | Each payment attempt shall link to its order with a unique operation ID. | **M** · DB uniqueness prevents duplicate charges per `(orderId, attemptId)` |
| **FR-5.3** | Payment status shall update strictly from validated provider callbacks/webhooks. | **M** · Rejects (`401`) invalid HMAC, stale timestamp (`> 5m`), or wrong amount |
| **FR-5.4** | Explicit payment states shall be tracked (`CREATED`…`SUCCEEDED`/`FAILED`/`REFUNDED`). | **M** · Authorization and capture distinguished cleanly |
| **FR-5.5** | Browser return from provider shall never alone mark an order paid. | **M** · Displays checking state until verified webhook arrives |
| **FR-5.6** | Customers shall see clear, safe payment results. | **M** · Maps provider codes without leaking raw internals |
| **FR-5.7** | Payment transitions shall log provider refs without sensitive card data. | **M** · Zero PAN/CVV/secrets in logs or Kafka payloads |
| **FR-5.8** | Timeouts and uncertain outcomes shall reconcile before any retry. | **M** · Status stays `PENDING` until provider status is confirmed |
| **FR-5.9** | Refunds and extra payment methods shall follow approved scope (`TBD-3`, `TBD-6`). | **S** · Refunds tracked independently without overwriting original payment |
| **FR-5.10** | Late `PaymentSucceeded` after reservation expiry shall trigger automatic refund. | **M** · Rejects oversell; emits `LatePaymentRefundRequested` (or alerts `COMPENSATION_REQUIRED`) |

<p align="center">
  <a href="./images/payment-refund-reconciliation.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/payment-refund-reconciliation.svg" alt="Figure 7: Payment Security, Signed Webhooks, Reconciliation & Refund Ledger" width="100%" />
  </a>
  <br />
  <em>Figure 7: Payment Security, 5-Point HMAC Webhook Verification, Ambiguous Timeout Reconciliation, Late-Webhook Auto-Refund &amp; Audited Refund Ledger (ADR-004) — <a href="./images/payment-refund-reconciliation.svg">Open Full-Page Vector View ↗</a></em>
</p>

## 4.6 Inventory Management
*Owner: `Inventory Service` (PostgreSQL ACID + Outbox) · Refs: [ADR-003](./adrs/ADR-003.md), [ADR-005](./adrs/ADR-005.md), [ADR-007](./adrs/ADR-007.md)*

| ID | Requirement | Priority & Acceptance Target |
|---|---|---|
| **FR-6.1** | Track authoritative `available`, `reserved`, and `committed` stock quantities. | **M** · DB `CHECK` constraints enforce non-negative quantities |
| **FR-6.2** | Publish stock availability changes for storefront display. | **M** · Emits `InventoryAvailabilityChanged` to `catalog.sync.v1` |
| **FR-6.3** | Atomically reserve stock before payment initiation. | **M** · Executes in Never-Cache PostgreSQL ACID transaction |
| **FR-6.4** | Commit reserved stock upon `OrderConfirmed`. | **M** · Idempotent transition `RESERVED → COMMITTED` |
| **FR-6.5** | Prevent concurrent checkouts from overselling stock. | **M** · 100 concurrent requests for last 1 unit → exactly 1 succeeds (`0` oversells) |
| **FR-6.6** | Allow authorized `ADMIN` users to adjust stock quantities. | **M** · Requires `ADMIN` role + `Idempotency-Key` |
| **FR-6.7** | Record stock adjustments with timestamp, actor, reason, and product. | **S** · Immutable adjustment ledger + audit event |
| **FR-6.8** | Release stock reservations on failure or TTL expiry (Proposed: 15m, `TBD-7`). | **M** · Atomic release emits `InventoryReservationReleased` |

<p align="center">
  <a href="./images/inventory-concurrency-locking.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/inventory-concurrency-locking.svg" alt="Figure 8: Flash-Sale Inventory Concurrency & Zero-Oversell Architecture" width="100%" />
  </a>
  <br />
  <em>Figure 8: Flash-Sale Inventory Concurrency &amp; Zero-Oversell Architecture showing Never-Cache PostgreSQL ACID row locking, 15m TTL recovery, and async CQRS badge sync (QAS-2) — <a href="./images/inventory-concurrency-locking.svg">Open Full-Page Vector View ↗</a></em>
</p>

## 4.7 Promotions & Coupon Quota Rollback
*Owner: `Promotion Service` (PostgreSQL + Outbox) · Refs: [ADR-003](./adrs/ADR-003.md), [ADR-005](./adrs/ADR-005.md)*

| ID | Requirement | Priority & Acceptance Target |
|---|---|---|
| **FR-7.1** | `ADMIN` users should create, edit, activate, deactivate, and expire promotions. | **S** · Emits `PromotionChanged` to sync Catalog CQRS |
| **FR-7.2** | Promotions may define UTC validity windows, eligibility, and usage caps. | **S** · Enforces start/end dates, min spend, and global/user caps |
| **FR-7.3** | Eligibility and coupon quota shall be atomically reserved during checkout. | **M** · Atomic `usage_count < max_usage` prevents concurrent over-redemption |
| **FR-7.4** | Applied discounts and net totals shall be displayed before order submission. | **M** · Reflected in checkout summary and order snapshot |
| **FR-7.5** | Expired or ineligible promotions shall be rejected cleanly. | **M** · Returns deterministic `422 PROMOTION_INELIGIBLE` |
| **FR-7.6** | Promotion rule updates and redemptions shall be audited. | **M** · Emits audited events with actor ID |
| **FR-7.7** | Reserved coupon quotas shall roll back on inventory or payment failure. | **M** · Consumes `PromotionReleaseRequested` → emits `PromotionReleased` |

## 4.8 Shipping & Delivery Tracking
*Owner: `Shipping Service` (PostgreSQL + Outbox) · Refs: [ADR-003](./adrs/ADR-003.md), [ADR-005](./adrs/ADR-005.md)*

| ID | Requirement | Priority & Acceptance Target |
|---|---|---|
| **FR-8.1** | Store delivery details required for physical shipment. | **M** · Validated address protected via per-user KMS encryption |
| **FR-8.2** | Create shipments **strictly after `OrderConfirmed`** (never on `OrderCreated`). | **S** · Subscribes only to `OrderConfirmed` (zero unpaid shipments) |
| **FR-8.3** | Display shipment status and carrier tracking number to customers. | **S** · Visible on customer order detail page |
| **FR-8.4** | Validate and record external carrier status webhooks. | **M** · Signature verified + deduplicated → `ShipmentDispatched`/`Delivered` |
| **FR-8.5** | Handle unavailable carrier APIs without falsely claiming delivery. | **M** · Circuit Breaker falls back to last verified status |
| **FR-8.6** | Carrier mappings shall align with the selected shipping vendor (`TBD-4`). | **S** · Isolated behind Shipping provider adapter |

## 4.9 Notifications
*Owner: `Notification Service` (PostgreSQL) · Refs: [ADR-002](./adrs/ADR-002.md), [ADR-003](./adrs/ADR-003.md)*

| ID | Requirement | Priority & Acceptance Target |
|---|---|---|
| **FR-9.1** | Send order confirmation notification upon `OrderConfirmed`. | **S** · Idempotent consumer — at most one confirmation per order |
| **FR-9.2** | Notify customers on payment failure, late-payment refund, and shipping updates. | **S** · Subscribes to `OrderCancelled`, `RefundCompleted`, `Shipment*` |
| **FR-9.3** | Include only necessary information in customer messages. | **M** · Zero credentials, JWTs, or card details |
| **FR-9.4** | Record notification delivery attempts and provider status. | **M** · Persists `SENT`/`FAILED`/`BOUNCED` + provider ref |
| **FR-9.5** | Retry transient delivery failures via non-blocking retry topics + DLT. | **S** · `1m → 5m → 30m` retries before alerting via `*.dlt` |
| **FR-9.6** | Notification outages shall never impact checkout or payment state. | **M** · Chaos test confirms `0%` checkout degradation during outage |

## 4.10 Immutable Audit Logging & OLAP Reporting
*Owners: `Audit Service` (WORM) & `Reporting & Analytics Service` (OLAP) · Refs: [ADR-003](./adrs/ADR-003.md), [ADR-007](./adrs/ADR-007.md)*

| ID | Requirement | Priority & Acceptance Target |
|---|---|---|
| **FR-10.1** | Record authentication, RBAC denial, and security access events. | **M** · Stored in WORM Audit with `correlationId` |
| **FR-10.2** | Record admin product, category, base-price, and inventory changes. | **M** · Captures actor, entity ID, timestamp, and diff |
| **FR-10.3** | Record order creation, state transitions, and Saga compensations. | **M** · Reconstructible end-to-end by `orderId` |
| **FR-10.4** | Record payment transitions, refunds, and provider references. | **M** · Full financial traceability without card data |
| **FR-10.5** | Record promotion and shipment lifecycle changes where enabled. | **S** · Consumes `promotion.events.v1` & `shipping.events.v1` |
| **FR-10.6** | Allow `ADMIN` and `OPERATOR` to search/filter audit records (read-only). | **M** · Filter by date, actor, entity ID, and event type |
| **FR-10.7** | Audit records shall be immutable (non-editable, non-deletable). | **M** · No DB `UPDATE`/`DELETE` grants + S3 Object Lock archival |
| **FR-10.8** | Provide operational reports (orders, sales, inventory, payments). | **S** · Served solely from isolated ClickHouse/OLAP store |
| **FR-10.9** | Reports shall enforce RBAC and never expose unauthorized customer PII. | **M** · `ADMIN`-only for customer/sales BI; operational metrics PII-free |

---

# 5. Quality Attributes & Business Rules

## 5.1 Measurable Quality Attribute Scenarios (Proposed Baseline)

> [!NOTE]
> Quantitative targets represent the **Proposed Architecture Baseline** pending final stakeholder sign-off (`TBD-1`, `TBD-10`).

| ID | Attribute | Scenario (Stimulus → Artifact) | Measurable Target | Mechanism |
|---|---|---|---|---|
| **QAS-1** | **Performance** *(NFR-1.3)* | 500 concurrent users browsing/searching catalog | **`p95 ≤ 1.5s`, `p99 ≤ 2.0s`**; `≥ 85%` cache hit; `0` sync joins | OpenSearch CQRS + Redis + CDN ([ADR-007](./adrs/ADR-007.md)) |
| **QAS-2** | **Concurrency** *(FR-6.5)* | 100 concurrent checkouts for last 1 stock unit | **Exactly 1 succeeds, 99 fail (`0` oversells)** | PostgreSQL ACID `available >= qty` ([ADR-005](./adrs/ADR-005.md)) |
| **QAS-3** | **Resilience** *(NFR-2.4)* | Payment provider latency > 8s or 5xx for 60s | Circuit opens within 20 calls; **browsing stays `< 2s`** | Circuit Breaker + Bulkhead ([ADR-006](./adrs/ADR-006.md)) |
| **QAS-4** | **Security** *(NFR-3.5)* | Customer requests another user's order or `/admin/*` | **`403 Forbidden` in `< 50ms`** + WORM audit entry | Local JWKS JWT + RBAC + IDOR check ([ADR-006](./adrs/ADR-006.md)) |
| **QAS-5** | **Privacy** *(Sec 6.2)* | Approved GDPR erasure for user with past orders | **Per-user DEK destroyed**; PII unreadable, audit intact | PII Minimization + KMS Crypto-Shredding ([ADR-006](./adrs/ADR-006.md)) |
| **QAS-6** | **Availability** *(NFR-4.1)* | Pod crash or primary DB failover during traffic | **`≥ 99.9%` uptime**; **`RTO ≤ 1h`**, **`RPO ≤ 5m`** | Multi-AZ HA + Outbox + WAL PITR ([ADR-008](./adrs/ADR-008.md)) |

<p align="center">
  <a href="./images/caching-and-data-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/caching-and-data-architecture.svg" alt="Figure 9: Multi-Layer Caching & Never-Cache ACID Architecture" width="100%" />
  </a>
  <br />
  <em>Figure 9: 4-Layer Read Scaling (L1 CDN → L2 Gateway → L3 Redis → L4 OpenSearch) supporting QAS-1 alongside the Strict Never-Cache PostgreSQL ACID Zone supporting QAS-2 — <a href="./images/caching-and-data-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

## 5.2 Additional Non-Functional Requirements
- **Performance & Scalability (`NFR-1.1`–`NFR-1.6`, `NFR-4.2`):** Stateless horizontal autoscaling; non-blocking async processing; mobile-friendly payloads; load-test sign-off prior to launch.
- **Reliability & Security (`NFR-2.1`–`NFR-2.6`, `NFR-3.1`–`NFR-3.10`):** Zero lost committed orders; explicit confirmation on high-impact admin actions; TLS 1.3 + internal mTLS; zero hardcoded secrets; scrubbed structured logs.
- **Quality & Governance (`NFR-4.3`–`NFR-4.9`):** Responsive UX, WCAG accessibility (`TBD-13`), OpenAPI + Schema Registry interoperability, Phase 1 cost efficiency, and end-to-end OpenTelemetry traceability.

<p align="center">
  <a href="./images/security-zero-trust-flow.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/security-zero-trust-flow.svg" alt="Figure 10: Zero-Trust AuthN, Local JWKS, RBAC, IDOR & Privacy Architecture" width="100%" />
  </a>
  <br />
  <em>Figure 10: Zero-Trust Authentication, Local JWKS Verification, Coarse RBAC, mTLS Service-Level IDOR Enforcement &amp; GDPR Crypto-Shredding (QAS-4, QAS-5, ADR-006) — <a href="./images/security-zero-trust-flow.svg">Open Full-Page Vector View ↗</a></em>
</p>

## 5.3 Business Rules (`BR-1`–`BR-12`)

| ID | Rule | Enforcing Service |
|---|---|---|
| **BR-1** | Only `ADMIN` users may create, edit, or publish products and categories. | Gateway + Product Catalog |
| **BR-2** | Products require valid title, category, and base price before publication. | Product Catalog |
| **BR-3** | Live authoritative base prices lock at checkout; price drift blocks submission (`FR-3.11`). | Order Management + Catalog |
| **BR-4** | Invalid or incomplete checkout payloads are rejected before order creation. | Order Management |
| **BR-5** | Stock-managed items must be atomically reserved before payment starts. | Inventory + Order Management |
| **BR-6** | Customers may access only their own private account and order records. | All Customer Services |
| **BR-7** | Orders are never marked paid without a cryptographically verified webhook or audited reconciliation. | Payment + Order Management |
| **BR-8** | Repeated requests/events never create duplicate orders, charges, or stock deductions. | Gateway + Outbox + Idempotency |
| **BR-9** | Promotions apply only when eligible & within quota; failed orders roll back quota (`FR-7.7`). | Promotion + Order Management |
| **BR-10** | Admin edits, security denials, and order/payment state transitions are immutably audited. | Audit Service (WORM) |
| **BR-11** | Cancellations, returns, and late-payment auto-refunds (`FR-5.10`) follow business policy (`TBD-6`). | Order + Payment + Inventory |
| **BR-12** | Customer PII and payment data comply with GDPR and payment security obligations. | User & Auth (KMS) + Payment |

---

# 6. Data, Privacy & Verification

## 6.1 Data Ownership, Privacy & Backups
- **Strict Isolation:** Each of the 11 services owns its private schema; cross-service links use opaque IDs only (zero cross-DB joins or foreign keys).
- **GDPR vs. Immutability:** Kafka events minimize PII (`userId` references); historical PII snapshots use per-user KMS Crypto-Shredding so erasure never breaks WORM audit trails ([ADR-006](./adrs/ADR-006.md)).
- **Backups & Recovery:** Daily encrypted PostgreSQL snapshots + continuous WAL PITR (`RTO ≤ 1h`, `RPO ≤ 5m`), S3 Object Lock for Audit archival, and quarterly restore drills ([ADR-008](./adrs/ADR-008.md)). OpenSearch/Redis/ClickHouse are rebuildable via Kafka replay.

## 6.2 Verification & Validation Matrix (ISO/IEC/IEEE 29148)

| Verification Type | Target Scope | Evidence / Tooling |
|---|---|---|
| **Unit & State Tests** | `FR-1.*`–`FR-10.*`, `BR-1`–`BR-12` | Automated tests for 10-state transitions, price-drift rejection, and OCC `version` locks |
| **Concurrency & Integration** | `FR-3.11`, `3.12`, `4.9`, `6.5`, `7.3`, `7.7`, `QAS-2` | Testcontainers (PG + Kafka + Redis): 100-thread flash-sale test (`0` oversells) + Outbox CDC |
| **Contract & Schema CI** | `Sec 3.2`, `NFR-4.6` | OpenAPI 3.1 diff + Kafka Schema Registry `BACKWARD` check + Pact tests |
| **Load & Chaos Drills** | `FR-5.8`, `5.10`, `9.6`, `QAS-1`, `QAS-3`, `QAS-6` | k6 load tests (`p95 ≤ 1.5s`) + Chaos tests (payment timeout, late webhook, Notify outage) |
| **Security & Privacy Audit** | `FR-1.4`, `4.8`, `5.3`, `10.7`, `QAS-4`, `QAS-5` | Automated RBAC/IDOR tests, HMAC webhook tamper tests, SAST/CVE scan, Crypto-Shredding drill |

<p align="center">
  <a href="./images/observability-resilience-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/observability-resilience-architecture.svg" alt="Figure 11: CI/CD Quality Gates, OpenTelemetry Observability & Disaster Recovery" width="100%" />
  </a>
  <br />
  <em>Figure 11: Automated CI/CD Quality Gates, OpenTelemetry Three Pillars, Circuit Breaker Isolation (QAS-3), and Multi-AZ WAL PITR Disaster Recovery (QAS-6, ADR-008) — <a href="./images/observability-resilience-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

# Appendix A: Glossary

| Term | Definition |
|---|---|
| **CQRS** | Separating transactional write DBs (PostgreSQL) from optimized read/search projections (OpenSearch + Redis) |
| **Crypto-Shredding** | Encrypting PII with a per-user KMS key so destroying the key achieves GDPR erasure without mutating immutable logs |
| **Idempotency** | Ensuring repeated HTTP requests or duplicate Kafka events produce identical state without duplicate side effects |
| **Mediator vs. Broker EDA** | Mediator uses a central orchestrator (Order Saga); Broker uses decoupled event fan-out (`OrderConfirmed`) |
| **OCC (Optimistic Locking)** | Using a `version` column to serialize concurrent conflicting updates safely without long DB locks |
| **QAS** | Quality Attribute Scenario — measurable NFR format (*Stimulus → Artifact → Response Measure*) |
| **Saga Pattern** | Multi-service workflow using local ACID transactions plus compensating actions on failure |
| **Transactional Outbox** | Writing domain state and outgoing event in one local ACID DB transaction, relayed via CDC to Kafka |
| **WORM** | Write-Once-Read-Many immutable storage preventing audit log edits or deletion |

---

# Appendix B: Embedded Analysis Models

*(Full standalone diagram catalog and Phased Deployment Roadmap are maintained in [Architecture Diagrams](./docs/architecture-diagrams.md).)*

## B.1 Hybrid Event-Driven Architecture

<p align="center">
  <a href="./images/event-driven-kafka-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/event-driven-kafka-architecture.svg" alt="Figure 12: Hybrid Event-Driven Architecture" width="100%" />
  </a>
  <br />
  <em>Figure 12: Hybrid Mediator + Broker Event-Driven Architecture over Apache Kafka with Mandatory Transactional Outbox, Schema Registry, and Non-Blocking Retry/DLT — <a href="./images/event-driven-kafka-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

## B.2 Simplified Bounded-Context Domain ERD

*(Solid boundaries = isolated Database-per-Service schemas; dashed arrows = opaque ID references across service boundaries — zero cross-DB foreign keys.)*

<p align="center">
  <a href="./images/bounded-context-erd.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/bounded-context-erd.svg" alt="Figure 13: Simplified Bounded-Context Domain ERD (Database-per-Service)" width="100%" />
  </a>
  <br />
  <em>Figure 13: Simplified Bounded-Context Domain ERD showing all 8 isolated service-owned entities linked strictly via opaque IDs — <a href="./images/bounded-context-erd.svg">Open Full-Page Vector View ↗</a></em>
</p>

## B.3 Unified Domain Lifecycle State Models (ADR-004 & ADR-005)

<p align="center">
  <a href="./images/system-lifecycles.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/system-lifecycles.svg" alt="Figure 14: Unified Domain Lifecycle State Models" width="100%" />
  </a>
  <br />
  <em>Figure 14: Unified Domain Lifecycle State Models — Canonical 10-State Order Machine, Payment &amp; Refund Lifecycle, Inventory Reservation TTL, Promotion Quota Rollback &amp; Post-Confirm Shipping — <a href="./images/system-lifecycles.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

# Appendix C: To Be Determined (TBD) Tracker

| ID | Open Item | Current Status |
|---|---|---|
| **TBD-1** | Exact peak concurrent users & throughput | Proposed Baseline (`500` storefront users) — Sign-off open |
| **TBD-2** | Exact media file formats & upload size limits | Open — Define at implementation (validated at Catalog/S3) |
| **TBD-3** | Selected external payment provider vendor | Open — Isolated via adapter in Payment Service ([ADR-004](./adrs/ADR-004.md)) |
| **TBD-4** | Selected external shipping carrier vendor | Open — Isolated in Shipping Service ([ADR-003](./adrs/ADR-003.md)) |
| **TBD-5** | Supported currencies, countries, languages, time zones | Open — Business stakeholder decision |
| **TBD-6** | Tax, shipping-fee, stacking, return & refund rules | Open — Business stakeholder decision |
| **TBD-7** | Exact inventory reservation TTL duration | Proposed Baseline (`15 min`) — Sign-off open ([ADR-005](./adrs/ADR-005.md)) |
| **TBD-8** | OIDC Identity Provider vendor (Keycloak/Auth0/Cognito) | Partially Resolved — OIDC + JWKS mandated ([ADR-006](./adrs/ADR-006.md)) |
| **TBD-9** | Legal data retention periods per jurisdiction | Partially Resolved — Crypto-Shredding defined ([ADR-006](./adrs/ADR-006.md)) |
| **TBD-10** | Final SLA uptime, latency percentile, RTO & RPO | Proposed Baseline (`99.9%`, `p95 ≤ 1.5s`, `1h/5m`) — Sign-off open |
| **TBD-11** | Email/SMS notification vendor (SES/SendGrid/Twilio) | Open — Isolated in Notification Service |
| **TBD-12** | Service boundaries, DBs, cache & message broker | **Resolved** — 11 services, Polyglot DB/Redis, Kafka ([ADR-001](./adrs/ADR-001.md)–[ADR-007](./adrs/ADR-007.md)) |
| **TBD-13** | Accessibility standard (e.g., WCAG 2.1 AA) | Open — UX / stakeholder decision |
| **TBD-14** | Whether guest checkout is supported | Open — Business stakeholder decision |
| **TBD-15** | Reviews, wishlists, recommendations, loyalty | Deferred to Phase 2+ Backlog |

---

# Appendix D: Requirements Traceability Matrix (RTM)

| Requirements | Owning Service(s) | ADRs | Verification |
|---|---|---|---|
| `FR-1.1`–`1.8`, `QAS-4` | User & Auth, API Gateway, Audit | ADR-003, 006, 008 | RBAC / IDOR Security Suite |
| `FR-2.1`–`2.9`, `QAS-1` | Product Catalog (PG + OpenSearch + Redis + S3) | ADR-003, 007 | k6 Load Test (`p95 ≤ 1.5s`) |
| `FR-3.1`–`3.12`, `BR-3` | Shopping Cart, Order Management | ADR-003, 005, 007 | Integration & Deduplication |
| `FR-4.1`–`4.10`, `BR-6` | Order Management | ADR-001, 002, 005, 006 | State-Matrix + OCC + IDOR |
| `FR-5.1`–`5.10`, `QAS-3` | Payment, Order Management | ADR-004, 005, 006 | HMAC Tamper + Chaos Drills |
| `FR-6.1`–`6.8`, `QAS-2` | Inventory | ADR-003, 005, 007 | 100-Thread Concurrency Test |
| `FR-7.1`–`7.7`, `BR-9` | Promotion | ADR-003, 005 | Quota & Rollback Tests |
| `FR-8.1`–`8.6` | Shipping | ADR-002, 003, 005 | Post-Confirm & Webhook Tests |
| `FR-9.1`–`9.6` | Notification | ADR-002, 003, 008 | Chaos Outage Isolation Test |
| `FR-10.1`–`10.9`, `QAS-5` | Audit (WORM), Reporting (OLAP) | ADR-003, 006, 007 | WORM + Crypto-Shredding Drill |
| `NFR-1.*`–`4.*`, `QAS-6` | Platform / All Services | ADR-001, 006, 007, 008 | Contract CI, Canary & PITR |
