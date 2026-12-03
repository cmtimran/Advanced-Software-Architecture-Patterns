---
title: "Software Requirements Specification for E-commerce System"
---

# Software Requirements Specification (SRS)
## E-Commerce System

### Document Control

| Attribute | Value |
|---|---|
| **Document Version** | 3.0 (Baseline Approved) |
| **Standard Compliance** | ISO/IEC/IEEE 29148:2018 (*Requirements Engineering*) |
| **Prepared By** | Lin Huaqian, Hossain Md Imran, Mammadov Yusif |
| **Organization** | University of Debrecen — *Advanced Software Architecture Patterns* |
| **Last Updated** | 03-12-2026 |
| **Architecture Baseline** | [ADR-001](./adrs/ADR-001.md) through [ADR-008](./adrs/ADR-008.md) (All Accepted) |

### Revision History

| Version | Date | Author / Phase | Summary of Changes |
|---:|---|---|---|
| 1.0 | 15-10-2026 | First Draft | Initial SRS draft for the E-commerce System |
| 2.0 | 03-12-2026 | Architecture Alignment | Aligned 11 canonical services + API Gateway/BFF, Database-per-Service, CQRS read store, and unified 10-state Order State Machine with ADR-001–ADR-007 |
| 3.0 | 03-12-2026 | ISO/IEC/IEEE 29148 Upgrade | Added Clickable TOC, MoSCoW Scope Matrix, RBAC Permission Matrix, Structured FR Acceptance Criteria + Distributed Edge-Case FRs (`FR-3.11`, `FR-3.12`, `FR-5.10`, `FR-7.7`), Quality Attribute Scenarios (QAS-1–QAS-6), Verification Matrix, Embedded C4/ERD/State Models, and Requirements Traceability Matrix (RTM) |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall Description, Actors & RBAC Matrix](#2-overall-description-actors--rbac-matrix)
3. [External Interface Requirements](#3-external-interface-requirements)
4. [System Features & Functional Requirements (with Acceptance Criteria)](#4-system-features--functional-requirements)
5. [Non-Functional Requirements, Quality Attribute Scenarios & Business Rules](#5-non-functional-requirements-quality-attribute-scenarios--business-rules)
6. [Data, Legal/Privacy, Backup & Verification Requirements](#6-data-legalprivacy-backup--verification-requirements)
7. [Appendix A: Glossary](#appendix-a-glossary)
8. [Appendix B: Embedded Analysis Models (C4, ERD & State Machine)](#appendix-b-embedded-analysis-models)
9. [Appendix C: To Be Determined (TBD) Tracker](#appendix-c-to-be-determined-tbd-tracker)
10. [Appendix D: Requirements Traceability Matrix (RTM)](#appendix-d-requirements-traceability-matrix-rtm)

---

# 1. Introduction

## 1.1 Purpose

This Software Requirements Specification (SRS) defines the functional, non-functional, security, compliance, and verification requirements for the **E-Commerce System** in accordance with **ISO/IEC/IEEE 29148:2018**.

The system enables customers to browse and search products with sub-2-second responsiveness, manage shopping carts, apply promotions, place orders, complete secure online payments, and track deliveries. Authorized staff can manage products, base prices, stock levels, promotions, customer orders, immutable audit logs, and operational reports.

Architecturally, the system adopts a **Hybrid Microservices + Event-Driven (Mediator & Broker) + CQRS/Multi-Layer Caching** architecture deployed in two pragmatic phases ([ADR-001](./adrs/ADR-001.md)–[ADR-008](./adrs/ADR-008.md); comparative justification in [Architecture Rationale](./docs/architecture-rationale.md)).

## 1.2 Document Conventions & Prioritization (MoSCoW)

- **Requirement Identifiers:** Functional Requirements (**FR**), Non-Functional Requirements (**NFR**), Quality Attribute Scenarios (**QAS**), Business Rules (**BR**), and open items (**TBD**).
- **Normative Verbs (ISO/IEC/IEEE 29148):** **shall** indicates a mandatory requirement; **should** indicates a recommended requirement; **may** indicates an optional capability.
- **MoSCoW Priorities:**
  - **Must (M):** Mandatory for Phase 1 MVP launch.
  - **Should (S):** Important business capability included in Phase 1/1.5 unless explicitly deferred.
  - **Could (C):** Desirable enhancement for Phase 2+.
  - **Won't (W):** Explicitly out of scope for the current release baseline.

## 1.3 Intended Audience

This SRS serves project stakeholders, software architects, backend/frontend engineers, QA/SRE engineers, security reviewers, and academic evaluators.

## 1.4 Product Scope & Release Boundary Matrix

| Scope Category | Included / Excluded Capabilities | Target Release |
|---|---|---|
| **In-Scope (Must — Core Commerce)** | Responsive Customer Storefront, Administration Portal, OIDC/JWT Auth + 4-role RBAC, Product Catalog (search, filter, sort, base prices, validated media), Shopping Cart, Price-Snapshot Checkout, Orchestrated Order Saga (10 states), External Payment Provider Integration (signed webhooks + auto-refund), Concurrency-Safe Inventory (TTL reservations), Immutable Audit Logs | **Phase 1 (MVP)** |
| **In-Scope (Should — Extended Operations)** | Promotions & Coupon Quota Reservation/Rollback, Shipping Carrier Tracking Integration, Asynchronous Email/SMS Notifications, Operational OLAP Reporting Dashboards, Account Recovery | **Phase 1 / 1.5** |
| **Deferred Backlog (Could)** | Product reviews & ratings, wishlists, personalized ML recommendations, loyalty points (`TBD-15`), multi-currency/multi-language expansion (`TBD-5`), guest checkout (`TBD-14`) | **Phase 2+** |
| **Explicitly Out-of-Scope (Won't)** | Physical Point-of-Sale (POS) terminals, warehouse barcode/RFID hardware, in-house card processing/PCI Level-1 vaulting, multi-vendor third-party seller marketplace, cryptocurrency payments | **Out of Scope** |

## 1.5 References

| Reference | Description |
|---|---|
| **ISO/IEC/IEEE 29148:2018** | *Systems and software engineering — Life cycle processes — Requirements engineering* |
| **ADR-001 through ADR-008** | Accepted Architecture Decision Records in [`./adrs/`](./adrs/ADR-001.md) |
| **Architecture Rationale** | Pattern trade-offs, Polyglot DBs & Multi-Layer Caching in [`./docs/architecture-rationale.md`](./docs/architecture-rationale.md) |
| **API & Event Contracts** | Canonical REST endpoints & Kafka topics in [`./docs/api-and-event-contracts.md`](./docs/api-and-event-contracts.md) |
| **Architecture Diagrams** | C4 Context, C4 Container, EDA, Caching & Saga SVGs/Mermaid in [`./docs/architecture-diagrams.md`](./docs/architecture-diagrams.md) |
| **External Provider Docs** | Payment, Shipping, and Notification vendor API specifications (`TBD-3`, `TBD-4`, `TBD-11`) |

---

# 2. Overall Description, Actors & RBAC Matrix

## 2.1 Product Perspective

The E-Commerce System is a distributed web-based platform consisting of:
- Two client applications: **Customer Storefront** and **Administration Portal**.
- A single **API Gateway / BFF** edge layer enforcing TLS 1.3, local JWKS JWT verification, coarse RBAC, distributed rate limiting, and `Idempotency-Key` protection ([ADR-006](./adrs/ADR-006.md)).
- **11 logical business microservices** with strict **Database-per-Service** ownership: `User & Authentication`, `Product Catalog` (with OpenSearch + Redis CQRS read store), `Shopping Cart`, `Order Management` (Saga Orchestrator), `Payment`, `Inventory`, `Promotion`, `Shipping`, `Notification`, `Audit` (WORM), and `Reporting & Analytics` (OLAP) — deployed pragmatically in **Phase 1 (4 coarse-grained units with isolated schemas) → Phase 2 (11 independent services)** ([ADR-001](./adrs/ADR-001.md), [ADR-003](./adrs/ADR-003.md), [ADR-007](./adrs/ADR-007.md)).
- **Apache Kafka + Schema Registry** for ordered, replayable event streaming via mandatory Transactional Outbox ([ADR-002](./adrs/ADR-002.md)).
- **OpenTelemetry Observability Stack** for structured logs, metrics, distributed traces, and SLO alerting ([ADR-008](./adrs/ADR-008.md)).

## 2.2 Product Functions Summary

The system shall provide: (1) multi-role identity & RBAC, (2) high-speed catalog browsing/search/filtering, (3) persistent shopping carts, (4) price-locked checkout & Orchestrated Saga order management, (5) isolated external payment processing & late-webhook protection, (6) oversell-proof inventory reservations, (7) coupon validation & rollback, (8) post-confirmation shipment tracking, (9) asynchronous notifications, and (10) separated immutable audit logging & OLAP operational reporting.

## 2.3 User Classes, Use Case Overview & RBAC Permission Matrix

| User Class | Role Claim | Primary Needs & Responsibilities |
|---|---|---|
| **Guest Customer** | *(Unauthenticated)* | Browse, search, filter, sort published products; view prices, images, and stock badges; manage temporary guest cart |
| **Registered Customer** | `CUSTOMER` | Manage own profile, persistent cart, checkout, online payments, order history, cancellation requests, and delivery tracking |
| **Customer Support Staff** | `SUPPORT` | Look up customer orders, payment status, and shipment tracking within least-privilege read permissions to assist customers |
| **Administrator** | `ADMIN` | Manage products, categories, base prices, media, stock adjustments, promotions, order overrides/refunds, audit search, and BI reports |
| **System Operator** | `OPERATOR` | Monitor OpenTelemetry metrics/health/Kafka DLT, manage Canary deployments/backups, and execute audited recovery on `COMPENSATION_REQUIRED` sagas |

### High-Level Actor Use Case Diagram

```mermaid
flowchart LR
    Guest["Guest Customer"] --> UC1["Browse, Search & Filter Catalog"]
    Guest --> UC2["Manage Guest Cart"]
    Cust["Registered Customer"] --> UC1
    Cust --> UC3["Checkout, Pay & Track Own Orders"]
    Cust --> UC4["Manage Profile & Request Erasure"]
    Supp["Customer Support"] --> UC5["Inspect Permitted Orders & Shipments"]
    Admin["Administrator"] --> UC6["Manage Catalog, Prices, Stock & Promos"]
    Admin --> UC7["Manage Orders, Refunds, Audits & BI Reports"]
    Ops["System Operator"] --> UC8["Monitor SLOs, Backups & Recover Stuck Sagas"]
```

### Canonical RBAC Permission Matrix

| Capability / Action | Guest | `CUSTOMER` | `SUPPORT` | `ADMIN` | `OPERATOR` |
|---|:---:|:---:|:---:|:---:|:---:|
| Browse / Search Published Catalog | Allow | Allow | Allow | Allow | Allow |
| Manage Shopping Cart | Guest Session | Own Cart | Deny | Deny | Deny |
| Submit Checkout & Pay | Deny *(TBD-14)* | Own Orders | Deny | Deny | Deny |
| View / Cancel Orders | Deny | **Own Only (IDOR)** | Read-Only (All) | Full (Audited) | Deny *(No PII)* |
| Create/Edit Products, Base Prices, Promos | Deny | Deny | Deny | Allow (Audited) | Deny |
| Adjust Inventory Quantities | Deny | Deny | Deny | Allow (Audited) | Deny |
| Initiate Manual Refund / Void | Deny | Deny | Request Only | Allow (Audited) | Deny |
| View Immutable Audit Logs | Deny | Deny | Limited | Allow (Read-Only) | Allow (Read-Only) |
| Edit / Delete Audit Logs (FR-10.7) | **Deny** | **Deny** | **Deny** | **Deny** | **Deny** |
| View Operational BI / Sales Reports | Deny | Deny | Deny | Allow | Operational Metrics |
| Replay Kafka DLT / Recover Stuck Sagas | Deny | Deny | Deny | Deny | Allow (Audited) |

## 2.4 Operating Environment

Accessible via modern desktop and mobile browsers (Chrome, Firefox, Safari, Edge). Backend services run as stateless OCI containers in private cloud subnets behind multi-AZ load balancers and the API Gateway.

## 2.5 Design and Implementation Constraints

- Customer Storefront shall be mobile-responsive and usable on constrained networks.
- All protected routes shall enforce API Gateway JWT validation + service-level RBAC/IDOR checks ([ADR-006](./adrs/ADR-006.md)).
- Raw card verification values (CVV) and primary account numbers (PAN) shall never be stored or logged by internal services ([ADR-004](./adrs/ADR-004.md)).
- Checkout, stock reservation, coupon quota enforcement, and payment verification shall execute against authoritative PostgreSQL ACID stores (**Never-Cache Zone**, [ADR-007](./adrs/ADR-007.md)).
- The architecture shall avoid unnecessary initial operational cost via the Phase 1 (4-unit) → Phase 2 (11-service) deployment strategy ([ADR-001](./adrs/ADR-001.md)).

## 2.6 User Documentation

The project should deliver customer storefront guidance, administrator operations guides, OpenAPI 3.1 developer documentation, and SRE operational runbooks (Saga recovery, DLT replay, and PostgreSQL PITR drills).

## 2.7 Assumptions and Dependencies

- **Assumptions:** Customers have modern browsers and internet access; administrators are trained and use MFA; business owners confirm tax, currency, return, and SLA policies prior to production release.
- **Dependencies:** Managed cloud infrastructure (PostgreSQL, Redis, OpenSearch, S3+CDN, Managed Kafka, KMS), OIDC identity provider (`TBD-8`), external payment gateway (`TBD-3`), shipping carrier API (`TBD-4`), and email/SMS provider (`TBD-11`).

---

# 3. External Interface Requirements

## 3.1 User Interfaces

The system shall provide two logically isolated web interfaces routed through the **API Gateway / BFF**:
- **Customer Storefront (`/api/v1/storefront/*`):** Responsive product browsing, search, faceted filtering, sorting, product detail view (description, CDN images, base price, discounts, stock status badge), shopping cart, checkout review (itemized subtotal, discounts, taxes, shipping, final total), provider-hosted payment handoff, order history, and shipment tracking.
- **Administration Portal (`/api/v1/admin/*`, MFA-protected):** Product/category/base-price/media management, audited inventory adjustments, promotion/coupon lifecycle management, order search/filtering/status overrides, authorized refund initiation, read-only immutable audit log search, and operational BI dashboards.

## 3.2 Hardware Interfaces

No specialized hardware interfaces are required. Optional POS or warehouse scanner hardware is explicitly out of scope.

## 3.3 Software Interfaces

| Interface | Purpose & Architectural Owner |
|---|---|
| **API Gateway / BFF** | Single external ingress; TLS 1.3, local JWKS JWT check, coarse RBAC, Redis rate limiting, `Idempotency-Key`, correlation IDs ([ADR-006](./adrs/ADR-006.md)) |
| **User & Authentication Service** | OIDC/OAuth2 sign-in, asymmetric JWT issuance, 4-role RBAC, GDPR KMS key lifecycle ([ADR-006](./adrs/ADR-006.md)) |
| **Service-Owned Databases** | Polyglot Database-per-Service: PostgreSQL 16+ (core ACID), Redis 7+ (Cart/Cache), WORM Audit store, ClickHouse/OLAP Reporting store ([ADR-007](./adrs/ADR-007.md)) |
| **Search & Read Store (CQRS)** | OpenSearch/Elasticsearch + Redis read projections delivering `< 2s` catalog browsing without cross-service joins ([ADR-007](./adrs/ADR-007.md)) |
| **Object Storage & CDN** | Validated product images served via Edge CDN; S3 Object Lock archival for immutable Audit logs ([ADR-007](./adrs/ADR-007.md)) |
| **Payment Provider API** | Hosted payment initiation, signed server-to-server webhooks, capture/void/refund isolated inside Payment Service ([ADR-004](./adrs/ADR-004.md)) |
| **Shipping Provider API** | Post-confirmation shipment creation, labels, and carrier status webhooks isolated inside Shipping Service ([ADR-003](./adrs/ADR-003.md)) |
| **Notification Provider** | Email/SMS delivery and delivery-status tracking isolated inside Notification Service ([ADR-003](./adrs/ADR-003.md)) |
| **Observability Stack** | OpenTelemetry structured logs, RED/USE/Saga metrics, distributed traces, and SLO alerts ([ADR-008](./adrs/ADR-008.md)) |
| **Message Broker** | Apache Kafka + Schema Registry (Debezium CDC Outbox, `orderId`/`productId` partitioning, Retry & DLT topics) ([ADR-002](./adrs/ADR-002.md), [ADR-007](./adrs/ADR-007.md)) |

## 3.4 Communications Interfaces

- External traffic shall use **HTTPS (TLS 1.3)**; internal service-to-service and Kafka traffic shall use **mTLS** ([ADR-006](./adrs/ADR-006.md)).
- Clients shall never connect directly to backend microservices or Apache Kafka.
- Synchronous internal/external calls shall enforce explicit timeouts, bounded jittered retries (idempotent paths only), **Circuit Breakers**, and **Bulkheads** ([ADR-006](./adrs/ADR-006.md)).
- External payment and shipping webhooks shall be verified via cryptographic HMAC signature + timestamp replay window (`≤ 5 minutes`).
- Detailed REST envelopes and Kafka topic contracts are defined in [API & Event Contracts](./docs/api-and-event-contracts.md).

---

# 4. System Features & Functional Requirements

## 4.1 User Registration, Authentication & RBAC
- **Owning Service:** `User & Authentication Service` + `API Gateway / BFF` | **ADRs:** [ADR-003](./adrs/ADR-003.md), [ADR-006](./adrs/ADR-006.md)
- **Key Edge Flows:** Brute-force login attempts throttled by Redis Token Bucket; failed logins persisted via durable local WAL to Audit Service; compromised accounts publish `TokenRevoked` (`jti` denylist).

| ID | Requirement | MoSCoW | Measurable Acceptance Criteria |
|---|---|:---:|---|
| **FR-1.1** | The system shall allow a visitor to create a customer account using required registration fields. | Must | Valid registration persists Argon2id-hashed password and returns `201 Created`; duplicate email returns `409 Conflict`. |
| **FR-1.2** | The system shall allow registered users to sign in and sign out securely. | Must | Login issues 15-min `RS256`/`EdDSA` JWT + rotating `HttpOnly`/`Secure` refresh cookie; sign-out revokes token `jti`. |
| **FR-1.3** | The system shall support role-based access for `CUSTOMER`, `ADMIN`, `SUPPORT`, and `OPERATOR`. | Must | JWT carries role claims verified locally via JWKS; every route enforces the Section 2.3 RBAC Matrix. |
| **FR-1.4** | The system shall prevent unauthorized users from accessing administrative functions. | Must | Any `CUSTOMER` or unauthenticated call to `/api/v1/admin/*` returns `401`/`403` at API Gateway and is audited. |
| **FR-1.5** | The system shall allow customers to view and update permitted profile information. | Must | Authenticated customer updates only own profile (`jwt.sub`); unauthorized target ID returns `403`. |
| **FR-1.6** | The system shall validate required account fields and return understandable error messages. | Must | Schema validation rejects malformed inputs with `400`/`422` using the standard error envelope. |
| **FR-1.7** | The system shall record important authentication and access events. | Must | Successful/failed logins, role changes, and lockouts reach Audit Service even during transient broker outages (local WAL). |
| **FR-1.8** | The system shall provide an account recovery process if enabled. | Should | Time-limited single-use recovery token invalidates active refresh tokens upon password reset. |

## 4.2 Product Catalog Management & CQRS Search
- **Owning Service:** `Product Catalog Service` (PostgreSQL Write + OpenSearch/Redis Read + S3/CDN) | **ADRs:** [ADR-003](./adrs/ADR-003.md), [ADR-007](./adrs/ADR-007.md)
- **Key Edge Flows:** Admin updates publish `ProductChanged` via Outbox to sync OpenSearch & invalidate Redis; cache misses use Single-Flight locking to prevent Cache Stampedes.

| ID | Requirement | MoSCoW | Measurable Acceptance Criteria |
|---|---|:---:|---|
| **FR-2.1** | The system shall display published products to customers. | Must | Unpublished/archived products never appear in `/api/v1/storefront/products` results. |
| **FR-2.2** | The system shall allow customers to browse products by category. | Must | Category queries serve from Redis/OpenSearch with cursor pagination. |
| **FR-2.3** | The system shall allow customers to search products using name, description, or attributes. | Must | OpenSearch full-text query returns relevant matches with typo tolerance in `< 100ms` p95. |
| **FR-2.4** | The system shall allow customers to filter and sort product listings. | Must | Supports filtering by category, price range, availability, and sorting by price/relevance/newest. |
| **FR-2.5** | The system shall display product details including description, CDN images, base price, discounts, and stock status. | Must | Single read query from CQRS model returns merged Product + Availability + Active Promo without sync cross-service joins. |
| **FR-2.6** | The system shall allow authorized `ADMIN` users to create, edit, publish, unpublish, and archive products. | Must | Changes persist atomically in Catalog PostgreSQL + Outbox and reflect in storefront search within `≤ 2s`. |
| **FR-2.7** | The system shall allow authorized `ADMIN` users to create and manage product categories. | Must | Category hierarchy updates validate referential integrity and invalidate affected cache keys. |
| **FR-2.8** | The system shall validate required product information and media uploads before publication. | Must | Missing base price/title/category blocks publication (`422`); uploads validate MIME, size, and malware scan (NFR-3.7). |
| **FR-2.9** | The system shall record important product, base-price, and category changes for audit purposes. | Must | Every admin mutation emits an audited event containing actor ID, timestamp, and before/after diff. |

## 4.3 Shopping Cart & Price-Validated Checkout
- **Owning Services:** `Shopping Cart Service` (Redis + PG backup) & `Order Management Service` | **ADRs:** [ADR-003](./adrs/ADR-003.md), [ADR-005](./adrs/ADR-005.md), [ADR-007](./adrs/ADR-007.md)
- **Key Edge Flows:** If a product's base price changes between cart review and checkout submission (BR-3), Order Management rejects the stale total (`409 PRICE_DRIFT_DETECTED`) and returns updated prices.

| ID | Requirement | MoSCoW | Measurable Acceptance Criteria |
|---|---|:---:|---|
| **FR-3.1** | The system shall allow customers to add an available product to the shopping cart. | Must | Adds item to Redis `HASH` in `< 50ms`; rejects unavailable/unpublished items. |
| **FR-3.2** | The system shall allow customers to change item quantity or remove cart items. | Must | Rejects non-positive/excessive quantities; removing last item leaves empty cart cleanly. |
| **FR-3.3** | The system shall display cart items, quantities, unit prices, and calculated subtotal. | Must | Displays accurate line totals matching Catalog base prices. |
| **FR-3.4** | The system shall validate product availability and permitted quantities during cart review and checkout. | Must | Checkout verifies authoritative stock via Inventory Service before order confirmation. |
| **FR-3.5** | The system shall display applicable discounts, delivery charges, taxes, and final total. | Must | Checkout summary itemizes base subtotal, promotion discount, shipping, tax, and net payable total. |
| **FR-3.6** | The system shall require customers to review the order summary before final submission. | Must | Checkout API requires explicit customer confirmation payload matching displayed total. |
| **FR-3.7** | The system shall collect required fulfillment/delivery details when physical delivery applies. | Must | Validates required address fields before accepting checkout. |
| **FR-3.8** | The system shall validate required checkout fields before accepting an order. | Must | Invalid payloads fail fast (`400`/`422`) without creating a `PENDING` order. |
| **FR-3.9** | The system shall provide a clear result when order submission succeeds or fails. | Must | Returns `orderId`, initial status (`PENDING`), and payment session URL or actionable error code. |
| **FR-3.10** | The system should preserve a registered customer's cart between sessions/visits. | Should | Registered carts persist asynchronously from Redis to PostgreSQL and reload after login. |
| **FR-3.11** | *(v3.0)* The system shall verify live authoritative base prices at checkout submission to prevent price drift (BR-3). | Must | Mismatch between submitted cart price and authoritative Catalog base price returns `409 PRICE_DRIFT_DETECTED` with live prices. |
| **FR-3.12** | *(v3.0)* The system shall idempotently clear the customer's active shopping cart upon `OrderConfirmed`. | Must | Shopping Cart Service consumes `OrderConfirmed` and clears purchased items; duplicate events cause no errors. |

## 4.4 Order Management & Saga Orchestration
- **Owning Service:** `Order Management Service` (PostgreSQL + Mandatory Outbox) | **ADRs:** [ADR-003](./adrs/ADR-003.md), [ADR-005](./adrs/ADR-005.md)
- **Key Edge Flows:** Concurrent events (`PaymentSucceeded` + `OrderCancellationRequested`) are serialized via PostgreSQL Optimistic Concurrency Control (`version` column) and the 10-state transition matrix.

| ID | Requirement | MoSCoW | Measurable Acceptance Criteria |
|---|---|:---:|---|
| **FR-4.1** | The system shall create a unique identifier for each accepted order. | Must | Generates globally unique, non-sequential ID (ULID/UUIDv7) per order. |
| **FR-4.2** | The system shall store immutable order items, quantities, price snapshots, totals, customer ref, and timestamps. | Must | Later Catalog price edits never mutate historical order line snapshots. |
| **FR-4.3** | The system shall display order confirmation information only after verified confirmation (`CONFIRMED`). | Must | UI distinguishes `PENDING`/`AWAITING_PAYMENT` from `CONFIRMED`. |
| **FR-4.4** | The system shall allow registered customers to view their order history. | Must | Paginated list scoped strictly to `jwt.sub`. |
| **FR-4.5** | The system shall allow customers to view the status and details of their own orders. | Must | Reflects authoritative 10-state lifecycle and linked shipment tracking. |
| **FR-4.6** | The system shall allow authorized staff (`ADMIN`, `SUPPORT`) to search, filter, and view orders. | Must | Supports filtering by order ID, status, date range, and customer ID per RBAC matrix. |
| **FR-4.7** | The system shall allow authorized `ADMIN` staff to update order status per defined workflow rules. | Must | Invalid state transitions are rejected (`409`); every override is audited. |
| **FR-4.8** | The system shall prevent customers from viewing or modifying orders belonging to other customers. | Must | Any cross-customer access attempt returns `403 Forbidden` and logs a security audit event. |
| **FR-4.9** | The system shall prevent duplicate order creation caused by repeated submission using idempotency keys. | Must | Replaying `POST /checkout` with the same `Idempotency-Key` returns the original order without creating duplicates. |
| **FR-4.10** | The system shall record all order state transitions and Saga compensations for audit purposes. | Must | Every transition writes to Outbox with `correlationId`, old state, new state, and actor/trigger. |

## 4.5 Payment Processing & Webhook Verification
- **Owning Service:** `Payment Service` (PostgreSQL + Mandatory Outbox + Embedded Microkernel Provider Adapter) | **ADRs:** [ADR-004](./adrs/ADR-004.md), [ADR-005](./adrs/ADR-005.md), [ADR-006](./adrs/ADR-006.md)
- **Key Edge Flows:** Payment is initiated **only after `InventoryReserved`**; external provider timeouts trigger reconciliation before any retry; late webhooks arriving after TTL cancellation trigger automatic refund (`FR-5.10`).

| ID | Requirement | MoSCoW | Measurable Acceptance Criteria |
|---|---|:---:|---|
| **FR-5.1** | The system shall initiate payment through the configured external payment provider for an eligible (reserved) order. | Must | Payment initiation runs only when order is in `AWAITING_PAYMENT` after reservation confirmation. |
| **FR-5.2** | The system shall associate each payment attempt with the relevant order via unique operation IDs. | Must | DB unique constraints prevent duplicate provider charges for the same `(orderId, attemptId)`. |
| **FR-5.3** | The system shall update payment status strictly from validated server-to-server provider responses/webhooks. | Must | Webhooks fail closed (`401`) if HMAC signature, 5-min replay timestamp, amount, or currency fails validation. |
| **FR-5.4** | The system shall track explicit payment states (`CREATED`, `PENDING`, `AUTHORIZED`, `SUCCEEDED`, `FAILED`, `CANCELLED`, `VOIDED`, `PARTIALLY_REFUNDED`, `REFUNDED`). | Must | Invalid state transitions are rejected; authorization and capture are distinguished. |
| **FR-5.5** | The system shall never mark an order paid solely because the customer's browser returns from the provider. | Must | Client return URL displays pending/checking state until signed webhook updates authoritative state. |
| **FR-5.6** | The system shall display an understandable payment result to the customer. | Must | Maps provider failure codes into safe, user-friendly messages without leaking raw provider internals. |
| **FR-5.7** | The system shall record payment status transitions and provider references without logging sensitive card data. | Must | Automated log scrubber verifies zero PAN/CVV/secrets in logs or Kafka payloads. |
| **FR-5.8** | The system shall handle payment timeouts and uncertain outcomes without false-positive paid states. | Must | Timeout keeps status `PENDING` and schedules provider reconciliation before any unsafe retry. |
| **FR-5.9** | Refund processing, partial payments, COD, and extra methods shall follow approved project scope (`TBD-3`, `TBD-6`). | Should | Refunds track independent refund IDs/states without overwriting original payment records. |
| **FR-5.10** | *(v3.0)* If a verified `PaymentSucceeded` webhook arrives after stock reservation expired and the order was `CANCELLED`, the system shall reject confirmation and trigger an automatic compensating refund (`LatePaymentRefundRequested`). | Must | Zero oversold orders confirmed; automatic refund initiated idempotently, or order escalates to `COMPENSATION_REQUIRED` with P1 alert if refund fails. |

## 4.6 Inventory Management & Concurrency Control
- **Owning Service:** `Inventory Service` (PostgreSQL ACID + Mandatory Outbox) | **ADRs:** [ADR-003](./adrs/ADR-003.md), [ADR-005](./adrs/ADR-005.md), [ADR-007](./adrs/ADR-007.md)

| ID | Requirement | MoSCoW | Measurable Acceptance Criteria |
|---|---|:---:|---|
| **FR-6.1** | The system shall store authoritative available, reserved, and committed quantities for stock-managed products. | Must | Invariant `available >= 0` and `reserved >= 0` enforced via DB `CHECK` constraints. |
| **FR-6.2** | The system shall publish stock availability changes for storefront display. | Must | Emits `InventoryAvailabilityChanged` (`IN_STOCK`/`LOW_STOCK`/`OUT_OF_STOCK`) to Kafka `catalog.sync.v1`. |
| **FR-6.3** | The system shall validate and atomically reserve stock before payment initiation. | Must | Reservation executes in Never-Cache PostgreSQL ACID transaction before `AWAITING_PAYMENT`. |
| **FR-6.4** | The system shall commit reserved stock upon `OrderConfirmed`. | Must | Moves quantity from `reserved` to `committed` idempotently on `OrderConfirmed`. |
| **FR-6.5** | The system shall prevent concurrent checkouts from overselling stock. | Must | Under 100 concurrent checkout requests for last 1 unit, exactly 1 reserves and 99 fail deterministically (`0` oversells). |
| **FR-6.6** | The system shall allow authorized `ADMIN` users to adjust inventory quantities. | Must | Admin endpoint requires `ADMIN` role + `Idempotency-Key` and updates stock atomically. |
| **FR-6.7** | The system should record inventory adjustments with timestamp, actor, reason, and product ID. | Should | Persists immutable adjustment ledger row and emits audit event. |
| **FR-6.8** | The system shall release stock reservations on payment/order failure or TTL expiry (Proposed: 15 min, `TBD-7`). | Must | `InventoryReleaseRequested` or expiry sweep atomically returns stock to `available` and emits `InventoryReservationReleased`. |

## 4.7 Promotions, Discounts & Quota Rollback
- **Owning Service:** `Promotion Service` (PostgreSQL + Mandatory Outbox) | **ADRs:** [ADR-003](./adrs/ADR-003.md), [ADR-005](./adrs/ADR-005.md)

| ID | Requirement | MoSCoW | Measurable Acceptance Criteria |
|---|---|:---:|---|
| **FR-7.1** | The system should allow authorized `ADMIN` users to create, edit, activate, deactivate, and expire promotions. | Should | Changes persist in PostgreSQL + emit `PromotionChanged` to update Catalog CQRS read model. |
| **FR-7.2** | A promotion may define validity period, eligibility conditions, usage limits, and discount rules. | Should | Enforces start/end timestamps (UTC), min order value, per-user cap, and global redemption cap. |
| **FR-7.3** | The system shall validate promotion eligibility and atomically reserve usage quota during checkout. | Must | Atomic `UPDATE usage_count = usage_count + 1 WHERE usage_count < max_usage` prevents concurrent coupon over-redemption. |
| **FR-7.4** | The system shall display the applied discount and updated order total before order submission. | Must | Discount line item appears clearly in checkout review and locked order snapshot. |
| **FR-7.5** | The system shall prevent expired or ineligible promotions from being applied. | Must | Expired/capped coupons return deterministic `422 PROMOTION_INELIGIBLE`. |
| **FR-7.6** | The system shall record important promotion changes and redemptions for audit purposes. | Must | All admin rule updates emit audited events. |
| **FR-7.7** | *(v3.0)* The system shall release reserved coupon usage quotas when inventory reservation or payment fails (`PromotionReleaseRequested`). | Must | Saga compensation restores coupon quota idempotently and emits `PromotionReleased`. |

## 4.8 Shipping & Order Tracking
- **Owning Service:** `Shipping Service` (PostgreSQL + Mandatory Outbox) | **ADRs:** [ADR-003](./adrs/ADR-003.md), [ADR-005](./adrs/ADR-005.md)

| ID | Requirement | MoSCoW | Measurable Acceptance Criteria |
|---|---|:---:|---|
| **FR-8.1** | The system shall store required delivery information for orders requiring physical shipping. | Must | Validated shipping address stored with per-user KMS PII protection. |
| **FR-8.2** | The system should create shipment records **strictly after `OrderConfirmed`** (never on `OrderCreated`). | Should | Shipping Service subscribes only to `OrderConfirmed`, eliminating unpaid-shipment bugs. |
| **FR-8.3** | The system should display available shipment status and carrier tracking information to the customer. | Should | Customer order detail screen shows tracking number and status timeline. |
| **FR-8.4** | The system shall validate and record shipping-status updates from external carriers. | Must | Carrier webhooks verify authenticity, deduplicate by event ID, and publish `ShipmentDispatched`/`ShipmentDelivered`. |
| **FR-8.5** | The system shall handle unavailable/delayed carrier tracking without falsely claiming delivery. | Must | Carrier API timeout falls back to last known verified status with Circuit Breaker protection. |
| **FR-8.6** | Supported carrier statuses and integrations shall align with selected carrier (`TBD-4`). | Should | Provider-specific mappings isolated behind Shipping adapter interface. |

## 4.9 Notifications
- **Owning Service:** `Notification Service` (PostgreSQL) | **ADRs:** [ADR-002](./adrs/ADR-002.md), [ADR-003](./adrs/ADR-003.md)

| ID | Requirement | MoSCoW | Measurable Acceptance Criteria |
|---|---|:---:|---|
| **FR-9.1** | The system should send an order confirmation notification upon `OrderConfirmed`. | Should | Consumes `OrderConfirmed` idempotently; duplicate events send at most one confirmation email. |
| **FR-9.2** | The system should notify customers about payment failures, late-payment refunds, and shipping updates. | Should | Subscribes to `OrderCancelled`, `RefundCompleted`, `ShipmentDispatched`, and `ShipmentDelivered`. |
| **FR-9.3** | Notifications shall contain only information necessary for the intended purpose. | Must | Never includes passwords, JWTs, or full payment details. |
| **FR-9.4** | The system shall record notification delivery attempts and provider outcomes. | Must | Stores delivery status (`SENT`/`FAILED`/`BOUNCED`) and provider reference ID. |
| **FR-9.5** | The system should retry failed notification delivery using bounded non-blocking retry topics + DLT. | Should | Transient SMTP/SMS errors retry (`1m → 5m → 30m`) before alerting via `*.dlt`. |
| **FR-9.6** | Notification failure shall never alter payment outcomes, block checkout, or duplicate orders. | Must | Verified via Chaos test: killing Notification Service has `0%` impact on checkout success rate. |

## 4.10 Immutable Audit Logging & Operational OLAP Reporting
- **Owning Services:** `Audit Service` (WORM PostgreSQL + S3 Object Lock) & `Reporting & Analytics Service` (ClickHouse / OLAP) | **ADRs:** [ADR-003](./adrs/ADR-003.md), [ADR-006](./adrs/ADR-006.md), [ADR-007](./adrs/ADR-007.md)

| ID | Requirement | MoSCoW | Measurable Acceptance Criteria |
|---|---|:---:|---|
| **FR-10.1** | The system shall record authentication, RBAC denial, and security access events. | Must | Captured in immutable Audit Service with actor, IP hash, action, outcome, and `correlationId`. |
| **FR-10.2** | The system shall record admin product, category, base-price, and inventory changes. | Must | Includes actor ID, target entity ID, timestamp, and change summary. |
| **FR-10.3** | The system shall record order creation, state transitions, and Saga compensations. | Must | Full lifecycle audit trail reconstructible by `orderId` or `correlationId`. |
| **FR-10.4** | The system shall record payment status transitions, refunds, and provider references. | Must | Tamper-evident financial traceability without sensitive card data. |
| **FR-10.5** | The system shall record promotion and shipment status changes where enabled. | Should | Consumes `promotion.events.v1` and `shipping.events.v1`. |
| **FR-10.6** | The system shall allow authorized staff (`ADMIN`, `OPERATOR`) to search/filter audit records. | Must | Read-only search by date range, actor, entity ID, and event type. |
| **FR-10.7** | Audit records shall be immutable and non-removable by customer and application staff accounts. | Must | DB role lacks `UPDATE`/`DELETE`; archived logs protected by S3 Object Lock (WORM). |
| **FR-10.8** | The system should provide operational reports for orders, sales, inventory, and payment outcomes. | Should | Served exclusively from isolated ClickHouse/OLAP store with zero load on live checkout PostgreSQL. |
| **FR-10.9** | Reports shall enforce RBAC and never expose unauthorized customer PII. | Must | Only `ADMIN` accesses sales/customer reports; operational metrics strip PII. |

---

# 5. Non-Functional Requirements, Quality Attribute Scenarios & Business Rules

## 5.1 Measurable Quality Attribute Scenarios (ISO/IEC/IEEE 29148 & SEI Bass Model)

> [!NOTE]
> Quantitative targets below represent the **Proposed Architecture Baseline** (subject to final stakeholder sign-off per `TBD-1` and `TBD-10`).

| QAS ID | Quality Attribute | Stimulus & Environment | Artifact | Measurable Response Target | Architectural Mechanism |
|---|---|---|---|---|---|
| **QAS-1** | **Performance** *(NFR-1.3)* | 500 concurrent users browsing, searching, and filtering catalog during normal/peak load | Product Catalog Read Path | **`p95 ≤ 1.5s`, `p99 ≤ 2.0s`**; Redis cache hit ratio `≥ 85%`; **0** sync calls to Inventory/Promotion | CQRS OpenSearch + L3 Redis + L1 Edge CDN ([ADR-007](./adrs/ADR-007.md)) |
| **QAS-2** | **Consistency & Concurrency** *(FR-6.5, NFR-4.8)* | 100 concurrent checkout requests for the last 1 available stock unit during a flash sale | Inventory & Order Services | **Exactly 1** reservation succeeds; **99** fail deterministically (**0 oversells**) | PostgreSQL ACID conditional `UPDATE available >= qty` (Never-Cache Zone, [ADR-005](./adrs/ADR-005.md), [ADR-007](./adrs/ADR-007.md)) |
| **QAS-3** | **Resilience & Fault Isolation** *(NFR-1.4, NFR-2.4)* | External Payment Provider latency exceeds 8s or returns `5xx` errors for 60 seconds | Payment Service & API Gateway | Circuit Breaker opens within 20 failed calls; Storefront browsing latency remains **`< 2.0s`**; zero duplicate charges | Timeouts, Circuit Breaker, Bulkhead, Idempotency Keys ([ADR-004](./adrs/ADR-004.md), [ADR-006](./adrs/ADR-006.md)) |
| **QAS-4** | **Security & IDOR Defense** *(NFR-3.1–3.6)* | Authenticated Customer A requests `GET /api/v1/storefront/orders/{orderB}` or `/api/v1/admin/*` | API Gateway & Order Management | **`403 Forbidden`** returned in `< 50ms`; security audit event recorded immutably | Local JWKS JWT validation + Coarse Gateway RBAC + Service Ownership Check ([ADR-006](./adrs/ADR-006.md)) |
| **QAS-5** | **Privacy vs. Auditability** *(FR-10.7, Sec 6.2)* | Legally approved GDPR erasure request for a customer with historical paid orders | User & Auth KMS + Audit Service | User's per-user DEK destroyed; historical PII cryptographically unreadable while financial totals & WORM audit hash chain remain intact | PII Minimization in Kafka + KMS Crypto-Shredding ([ADR-006](./adrs/ADR-006.md)) |
| **QAS-6** | **Availability & Recovery** *(NFR-2.3, NFR-4.1)* | Primary PostgreSQL node failure or service pod crash during live traffic | Kubernetes & Managed PostgreSQL | Storefront/Checkout monthly uptime **`≥ 99.9%`**; **`RTO ≤ 1 hour`**, **`RPO ≤ 5 minutes`**; zero lost committed events | Multi-AZ HA, Mandatory Transactional Outbox, Continuous WAL PITR ([ADR-007](./adrs/ADR-007.md), [ADR-008](./adrs/ADR-008.md)) |

## 5.2 Core Non-Functional Requirements Summary

- **Performance (NFR-1.1–NFR-1.6):** Horizontal autoscaling for customer-facing services; non-blocking async processing for payments, notifications, and analytics; mobile-friendly low-bandwidth payload sizing; explicit load-test sign-off before production.
- **Reliability & Recovery (NFR-2.1–NFR-2.6):** Zero accidental loss of accepted orders (PostgreSQL ACID + Outbox); traceable order-to-payment mapping; automated encrypted backups & quarterly restore drills; explicit admin confirmation for destructive actions.
- **Security (NFR-3.1–NFR-3.10):** TLS 1.3 externally, mTLS internally; OIDC/JWT + RBAC + IDOR protection; validated media uploads; zero raw PII/secrets in logs or source control; PCI-minimized hosted payment integration.
- **Software Quality Attributes (NFR-4.1–NFR-4.9):** Availability (`99.9%` proposed baseline), Scalability (Phase 1→2 extraction), Usability, Auditability, Maintainability (11 bounded contexts), Interoperability (OpenAPI + Schema Registry), Cost Efficiency (Phase 1 consolidated units), Consistency (Orchestrated Saga + OCC), Accessibility (`TBD-13`, e.g., WCAG 2.1 AA).

## 5.3 Business Rules

| Rule ID | Business Rule Statement | Enforcing Component |
|---|---|---|
| **BR-1** | Only authorized `ADMIN` users may create, edit, or publish products and categories. | API Gateway + Product Catalog |
| **BR-2** | A product must contain all mandatory fields (title, category, valid base price) before publication. | Product Catalog |
| **BR-3** | Live authoritative base prices shown during checkout shall determine the order total; price drift blocks submission (`FR-3.11`). | Order Management + Product Catalog |
| **BR-4** | An order shall not be accepted if required checkout or delivery fields are invalid or incomplete. | Order Management |
| **BR-5** | Stock-managed products shall be atomically reserved against Inventory rules before payment initiation. | Inventory + Order Management |
| **BR-6** | Customers may access only their own private account and order records (`IDOR` strict isolation). | All Customer-Facing Services |
| **BR-7** | An order shall never be marked paid without a cryptographically validated payment webhook or audited reconciliation. | Payment + Order Management |
| **BR-8** | Repeated checkout, payment, or event deliveries shall never produce duplicate orders, charges, or stock deductions. | API Gateway + Outbox + Idempotency Stores |
| **BR-9** | Discounts apply only when eligibility and atomic redemption caps are satisfied; failed orders release coupon quotas (`FR-7.7`). | Promotion + Order Management |
| **BR-10** | All administrative changes, security events, and order/payment transitions shall be immutably auditable. | Audit Service (WORM) |
| **BR-11** | Order cancellation, returns, late-payment refunds (`FR-5.10`), and restocking follow approved business policies (`TBD-6`). | Order Management + Payment + Inventory |
| **BR-12** | Customer PII and payment references shall comply with applicable privacy (GDPR) and payment regulations. | User & Auth (KMS) + Payment |

---

# 6. Data, Legal/Privacy, Backup & Verification Requirements

## 6.1 Data Ownership & Retention

Each of the 11 logical services owns its private database schema (Database-per-Service — [ADR-003](./adrs/ADR-003.md), [ADR-007](./adrs/ADR-007.md)). Cross-service references use opaque IDs only (zero cross-service foreign keys or shared database queries). Exact retention periods per legal jurisdiction remain `TBD-9`.

## 6.2 Legal, Privacy & Regulatory Compliance

- Compliance with applicable data-protection (e.g., GDPR) and consumer-protection regulations for target markets (`TBD-5`).
- PCI-DSS scope minimized via external provider-hosted checkout/tokenization ([ADR-004](./adrs/ADR-004.md)).
- Right-to-erasure reconciled with immutable audit/financial compliance via **PII Minimization in Kafka Events + KMS Crypto-Shredding** ([ADR-006](./adrs/ADR-006.md)).

## 6.3 Backup, Recovery & Disaster Recovery

- Automated daily encrypted PostgreSQL snapshots + continuous WAL archiving supporting Point-in-Time Recovery (**Proposed Baseline: `RTO ≤ 1h`, `RPO ≤ 5m`**, `TBD-10`).
- S3 versioning + cross-region replication for product media; S3 Object Lock (WORM) for archived Audit records.
- Derived read stores (OpenSearch, Redis, ClickHouse) are rebuildable from authoritative PostgreSQL + Kafka log replay.
- Documented quarterly restore drills verified by System Operators ([ADR-008](./adrs/ADR-008.md)).

## 6.4 Verification & Validation Matrix (ISO/IEC/IEEE 29148 Section 5)

| Verification Method | Target Requirements | Tooling / Evidence Required |
|---|---|---|
| **Unit & Domain State Tests** | `FR-1.*`–`FR-10.*`, `BR-1`–`BR-12` | Automated unit suites verifying 10-state transitions, price-drift detection, and OCC `version` conflict handling |
| **Integration & Concurrency Tests** | `FR-3.11`, `FR-3.12`, `FR-4.9`, `FR-6.5`, `FR-7.3`, `FR-7.7`, `QAS-2` | Testcontainers (PostgreSQL + Kafka + Redis): 100-thread flash-sale reservation test (`0` oversells) & Outbox CDC verification |
| **Contract & Schema Compatibility** | `Sec 3.3`, `Sec 3.4`, `NFR-4.6` | CI OpenAPI 3.1 diff + Kafka Schema Registry `BACKWARD` compatibility check + Pact contract tests |
| **Load & Stress Benchmarking** | `NFR-1.1`–`NFR-1.6`, `QAS-1` | k6 / JMeter staging runs validating `p95 ≤ 1.5s`, `p99 ≤ 2.0s` at 500+ concurrent storefront users |
| **Chaos & Failure Injection** | `FR-5.8`, `FR-5.10`, `FR-9.6`, `QAS-3`, `QAS-6` | Simulated payment timeouts, late webhooks after 15-min expiry, duplicate Kafka deliveries, Notification outage, and Redis failover |
| **Security & Compliance Audit** | `FR-1.4`, `FR-4.8`, `FR-5.3`, `FR-10.7`, `QAS-4`, `QAS-5` | Automated RBAC/IDOR test suite, webhook HMAC tamper tests, SAST/CVE container scan, and Crypto-Shredding erasure drill |

---

# Appendix A: Glossary

| Term | Definition |
|---|---|
| **Bounded Context / Microservice** | An autonomous business capability owning its logic, API/event contracts, and private data store |
| **CQRS (Command Query Responsibility Segregation)** | Separating transactional write stores (PostgreSQL) from optimized read/search projections (OpenSearch + Redis) |
| **Crypto-Shredding** | Encrypting PII with a per-user KMS key so destroying the key fulfills GDPR erasure without altering immutable audit/financial logs |
| **Idempotency** | Guaranteeing that repeated HTTP requests or duplicate Kafka events produce the exact same state without duplicate side effects |
| **Mediator vs. Broker EDA** | Two primary EDA topologies: Mediator uses a central orchestrator (Order Saga); Broker uses decentralized event fan-out (`OrderConfirmed`) |
| **OCC (Optimistic Concurrency Control)** | Row-version (`version`) checking during updates to safely serialize concurrent conflicting events without long DB locks |
| **QAS (Quality Attribute Scenario)** | Measurable six-part non-functional specification (*Source, Stimulus, Environment, Artifact, Response, Response Measure*) |
| **Saga Pattern** | Coordinating multi-service transactions via local ACID commits and explicit compensating business actions on failure |
| **Transactional Outbox** | Persisting domain updates and outgoing events in the same local ACID DB transaction, relayed reliably via CDC to Kafka |
| **WORM (Write-Once-Read-Many)** | Append-only immutable storage preventing modification or deletion of compliance audit logs |

---

# Appendix B: Embedded Analysis Models

Full high-resolution diagrams and supplementary views are maintained in [Architecture Diagrams](./docs/architecture-diagrams.md).

## B.1 C4 Level 1 — System Context Diagram

![C4 System Context Diagram](./images/c4-system-context.svg)

## B.2 C4 Level 2 — Container & Microservices Architecture

![C4 Container Architecture Diagram](./images/c4-container-architecture.svg)

## B.3 High-Level Bounded-Context Domain Data Model (ERD)

*(Each service owns its tables exclusively; dashed links represent opaque ID references across service boundaries — zero cross-database foreign keys.)*

```mermaid
erDiagram
    USER_ACCOUNT {
        uuid user_id PK
        string email UK
        string role
        string kms_key_id
    }
    PRODUCT {
        uuid product_id PK
        uuid category_id FK
        string sku UK
        decimal base_price
        string status
        string media_cdn_ref
    }
    INVENTORY_ITEM {
        uuid product_id PK
        int available_qty
        int reserved_qty
        int committed_qty
    }
    STOCK_RESERVATION {
        uuid reservation_id PK
        uuid order_id
        uuid product_id FK
        int qty
        string status
        timestamp expires_at
    }
    PROMOTION_REDEMPTION {
        uuid redemption_id PK
        uuid promo_id FK
        uuid order_id
        string status
    }
    ORDER_RECORD {
        uuid order_id PK
        uuid customer_id
        string status
        decimal total_amount
        int version
    }
    ORDER_ITEM_SNAPSHOT {
        uuid item_id PK
        uuid order_id FK
        uuid product_id
        decimal locked_unit_price
        int qty
    }
    PAYMENT_TX {
        uuid payment_id PK
        uuid order_id
        string idempotency_key UK
        string provider_ref
        string status
        decimal amount
    }
    SHIPMENT {
        uuid shipment_id PK
        uuid order_id
        string carrier_tracking_no
        string status
    }
    AUDIT_LOG_WORM {
        uuid audit_id PK
        string actor_id
        string event_type
        string correlation_id
        timestamp occurred_at
    }

    ORDER_RECORD ||--|{ ORDER_ITEM_SNAPSHOT : "contains"
    INVENTORY_ITEM ||--o{ STOCK_RESERVATION : "locks"
    USER_ACCOUNT ||..o{ ORDER_RECORD : "customer_id ref"
    PRODUCT ||..o{ INVENTORY_ITEM : "product_id ref"
    ORDER_RECORD ||..o{ STOCK_RESERVATION : "order_id ref"
    ORDER_RECORD ||..o{ PROMOTION_REDEMPTION : "order_id ref"
    ORDER_RECORD ||..o{ PAYMENT_TX : "order_id ref"
    ORDER_RECORD ||..o| SHIPMENT : "order_id ref"
```

## B.4 Canonical 10-State Order State Machine (Aligned with ADR-005)

```mermaid
stateDiagram-v2
    [*] --> PENDING : Checkout Accepted (Price Snapshot Locked)
    PENDING --> AWAITING_PAYMENT : Inventory & Promotion Reserved
    PENDING --> CANCELLATION_PENDING : Partial Reservation Failed
    PENDING --> CANCELLED : Reservation Failed (Nothing Reserved)

    AWAITING_PAYMENT --> CONFIRMED : Verified PaymentSucceeded / Authorized
    AWAITING_PAYMENT --> CANCELLATION_PENDING : PaymentFailed / TTL Expired / Cancelled

    CONFIRMED --> PROCESSING : ShipmentCreated
    CONFIRMED --> CANCELLATION_PENDING : Post-Confirm Cancellation

    PROCESSING --> SHIPPED : ShipmentDispatched
    PROCESSING --> CANCELLATION_PENDING : Pre-Dispatch Cancellation

    SHIPPED --> DELIVERED : ShipmentDelivered
    DELIVERED --> COMPLETED : Settlement / Return Window Closed
    COMPLETED --> [*]

    CANCELLATION_PENDING --> CANCELLED : All Compensations Completed
    CANCELLATION_PENDING --> COMPENSATION_REQUIRED : Compensation Exhausted

    CANCELLED --> COMPENSATION_REQUIRED : Late Payment Auto-Refund Failed
    COMPENSATION_REQUIRED --> CANCELLED : Audited Operator Recovery
    COMPENSATION_REQUIRED --> CONFIRMED : Audited Operator Recovery
```

---

# Appendix C: To Be Determined (TBD) Tracker

| ID | Item | Status / Reference |
|---|---|---|
| **TBD-1** | Exact maximum expected concurrent users and peak request volume | Proposed Baseline (`500` concurrent storefront users) — Final stakeholder sign-off open |
| **TBD-2** | Exact product image and file upload formats and size limits | Open — Define during implementation (validated at Product Catalog / S3 boundary) |
| **TBD-3** | Selected external payment provider vendor and commercial terms | Open — Architecture isolated via Microkernel adapter in Payment Service ([ADR-004](./adrs/ADR-004.md)) |
| **TBD-4** | Selected external shipping carrier vendor and API contract | Open — Architecture isolated inside Shipping Service ([ADR-003](./adrs/ADR-003.md)) |
| **TBD-5** | Supported currencies, countries, languages, and time zones | Open — Business stakeholder decision |
| **TBD-6** | Tax, shipping-fee, discount stacking, cancellation, return, and refund rules | Open — Business stakeholder decision |
| **TBD-7** | Exact inventory reservation TTL duration and stock-commit timing | Proposed Baseline (`15 min` TTL; commit on `OrderConfirmed`) — Final confirmation open ([ADR-005](./adrs/ADR-005.md)) |
| **TBD-8** | OIDC Identity Provider vendor (e.g., Keycloak / Auth0 / Cognito) | Partially Resolved — OIDC + Asymmetric JWT/JWKS + RBAC mandated in [ADR-006](./adrs/ADR-006.md) |
| **TBD-9** | Data retention and deletion periods per legal jurisdiction | Partially Resolved — PII minimization + KMS Crypto-Shredding defined in [ADR-006](./adrs/ADR-006.md) |
| **TBD-10** | Availability SLA target, performance test percentile, RTO, and RPO | Proposed Baseline (`99.9%`, `p95 ≤ 1.5s`, `RTO ≤ 1h`, `RPO ≤ 5m`) — Final stakeholder sign-off open ([ADR-008](./adrs/ADR-008.md)) |
| **TBD-11** | Notification channel vendors (AWS SES, SendGrid, Twilio) | Open — Isolated inside Notification Service ([ADR-003](./adrs/ADR-003.md)) |
| **TBD-12** | Final service boundaries, databases, caching, and message-broker choice | **Resolved** — 11 logical services (Phase 1→2), PostgreSQL/Redis/OpenSearch/S3/WORM/OLAP, Apache Kafka + Schema Registry ([ADR-001](./adrs/ADR-001.md)–[ADR-007](./adrs/ADR-007.md)) |
| **TBD-13** | Accessibility standard (e.g., WCAG 2.1 AA) and acceptance criteria | Open — UX / stakeholder decision |
| **TBD-14** | Whether guest checkout is supported | Open — Business stakeholder decision |
| **TBD-15** | Whether reviews, wishlists, recommendations, and loyalty features are in scope | Deferred to Phase 2+ Backlog |

---

# Appendix D: Requirements Traceability Matrix (RTM)

| Requirement Group / IDs | Business Capability | Owning Service(s) | Governing ADRs | Primary Verification Method |
|---|---|---|---|---|
| `FR-1.1`–`FR-1.8`, `QAS-4` | AuthN, 4-Role RBAC & Access Audit | User & Auth, API Gateway, Audit | ADR-003, ADR-006, ADR-008 | Automated RBAC/IDOR Security Suite |
| `FR-2.1`–`FR-2.9`, `QAS-1` | Catalog, Base Price, Media & `< 2s` Search | Product Catalog (PG + OpenSearch + Redis + S3/CDN) | ADR-003, ADR-007 | k6 Load Test (`p95 ≤ 1.5s`) + Integration |
| `FR-3.1`–`FR-3.12`, `BR-3` | Cart, Price-Drift Check & Cart Clearing | Shopping Cart, Order Management | ADR-003, ADR-005, ADR-007 | Integration & Event Deduplication Tests |
| `FR-4.1`–`FR-4.10`, `BR-6` | Order Lifecycle, Saga, OCC & Idempotency | Order Management | ADR-001, ADR-002, ADR-005, ADR-006 | Unit State-Matrix + Concurrency + IDOR Tests |
| `FR-5.1`–`FR-5.10`, `QAS-3` | External Payments, Webhooks & Late Refund | Payment, Order Management | ADR-004, ADR-005, ADR-006 | Webhook HMAC Tamper + Chaos Timeout/Late-Webhook Tests |
| `FR-6.1`–`FR-6.8`, `QAS-2` | Oversell-Proof Stock & TTL Reservations | Inventory | ADR-003, ADR-005, ADR-007 | 100-Thread Flash-Sale Concurrency Test (`0` oversells) |
| `FR-7.1`–`FR-7.7`, `BR-9` | Promotions, Atomic Quota & Rollback | Promotion | ADR-003, ADR-005 | Concurrent Redemption & Compensation Tests |
| `FR-8.1`–`FR-8.6` | Post-Confirmation Shipping & Tracking | Shipping | ADR-002, ADR-003, ADR-005 | Post-`OrderConfirmed` Event & Carrier Webhook Tests |
| `FR-9.1`–`FR-9.6` | Async Notifications & Fault Isolation | Notification | ADR-002, ADR-003, ADR-008 | Chaos Outage Test (`0%` Checkout Impact) |
| `FR-10.1`–`FR-10.9`, `QAS-5` | Immutable WORM Audit & OLAP BI Reports | Audit (WORM), Reporting & Analytics (OLAP) | ADR-003, ADR-006, ADR-007 | Immutability Role Check + Crypto-Shredding Drill |
| `NFR-1.*`–`NFR-4.*`, `QAS-6` | SLOs, Observability, CI/CD & PITR Recovery | Platform / All Services | ADR-001, ADR-006, ADR-007, ADR-008 | Contract/Schema CI, Canary Rollback & PITR Restore Drills |
