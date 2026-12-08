# Advanced Software Architecture Patterns — E-Commerce System

## 1. Project Overview

This repository documents the **ISO/IEC/IEEE 29148:2018** Software Requirements Specification (**SRS v3.3**), **8 Accepted Architecture Decision Records (ADR-001–ADR-008)**, full **7-Layer Technology Stack**, comparative architectural pattern trade-off analysis, API/Kafka event contracts, **15 custom zoom-safe vector SVG diagrams**, and an executive **13-slide presentation deck** for a production-grade **E-Commerce System**.

### Why This Architecture Wins (Summary)

Across the major software architecture patterns (*Layered, Event-Driven, Microkernel, Microservices, Space-Based*), no single pattern solves every e-commerce demand on its own — Layered fails flash-sale scaling, Pure Microservices suffers low performance on distributed joins, Pure Broker EDA breaks complex payment/stock compensations, Microkernel has low top-level scalability, and Space-Based is ill-suited for ACID relational ledgers.

Our **Hybrid Architecture** eliminates every individual weakness:
- **Microservices (Phase 1: 4 units → Phase 2: 11 services):** Domain autonomy, fault isolation, and targeted scaling without premature small-team overhead ([ADR-001](./adrs/ADR-001.md)).
- **Mediator EDA (Orchestrated Order Saga) + Broker EDA (Kafka Fan-out):** Reservation-first gated checkout with automatic compensation + decoupled downstream consumers ([ADR-002](./adrs/ADR-002.md), [ADR-005](./adrs/ADR-005.md)).
- **CQRS + 4-Layer Caching (`Edge CDN → API Gateway → Redis 7+ → OpenSearch`):** Solves Microservices' read-performance penalty (`p95 ≤ 1.5s`) while enforcing a strict **Never-Cache Zone** on PostgreSQL ACID checkout/stock writes ([ADR-007](./adrs/ADR-007.md)).
- **Embedded Microkernel Adapters:** Isolates external Payment, Shipping, and Promotion rules to prevent vendor lock-in ([ADR-004](./adrs/ADR-004.md)).

> Full comparative scoring matrix, database trade-offs, and cache failure defenses (Stampede, Penetration, Avalanche): **[Architecture Rationale Deep-Dive](./docs/architecture-rationale.md)**.

---

## 2. Documentation & ADR Index

| Document | Status | Summary |
|---|---|---|
| [Software Requirements Specification (SRS v3.3)](./Software%20Requirements%20Specification.md) | **Baseline v3.3** | ISO/IEC/IEEE 29148:2018, List of Figures (14 Zoom-Safe Vector Figures), MoSCoW, RBAC Matrix, QAS, Verification Plan, ERD & RTM |
| [Architecture Presentation Deck (13 Slides)](./E-Commerce%20System%20Architecture%20Patterns.pptx) | **Final Deck** | Minimalist executive PPTX covering Pattern Trade-Offs, 11 Services, Saga, State Machines, DBs, Caching & Zero-Trust |
| [Architecture Rationale (Patterns, DB & Caching)](./docs/architecture-rationale.md) | **Current** | 5-pattern trade-off scoring, Pattern Synergy SVG, Polyglot DB rationale, 4-Layer Redis/CDN caching & Never-Cache Zones |
| [Architecture & Technology Stack](./docs/tech-stack.md) | **Current** | Complete 7-layer production stack, service-to-stack matrix, and CI/CD + Multi-AZ K8s Observability/DR topology |
| [API & Kafka Event Contract Catalog](./docs/api-and-event-contracts.md) | **Current** | REST response envelopes, external endpoint catalog, Kafka topic specs, partition keys & retry/DLT policies |
| [Architecture Diagrams Catalog (All 15 Vector SVGs)](./docs/architecture-diagrams.md) | **Current** | Complete full-page zoom-ready catalog of all 15 custom Light vector SVGs across C4, Checkout, Payment, Inventory, Security, Lifecycles, ERD, EDA, Caching & CI/CD |
| [ADR-001: Use Microservices Architecture](./adrs/ADR-001.md) | **Accepted** | 11 logical business services + Phase 1 (4-unit) to Phase 2 (11-service) deployment strategy |
| [ADR-002: Adopt Event-Driven Communication](./adrs/ADR-002.md) | **Accepted** | Apache Kafka + Schema Registry, mandatory Transactional Outbox, PII minimization |
| [ADR-003: Define Business Service Boundaries](./adrs/ADR-003.md) | **Accepted** | Authoritative data ownership (base Price, Media, CQRS, Promotion rollback, separated Audit vs Reporting) |
| [ADR-004: Integrate External Payment Service](./adrs/ADR-004.md) | **Accepted** | Provider isolation, reservation-first initiation, signed webhooks, Circuit Breakers, reconciliation |
| [ADR-005: Coordinate Order, Payment, and Inventory States](./adrs/ADR-005.md) | **Accepted** | Orchestrated Saga, 10-state Order State Machine, Optimistic Locking, Late-Payment Auto-Refund |
| [ADR-006: API Gateway, AuthN/RBAC, Privacy & Resilience](./adrs/ADR-006.md) | **Accepted** | Edge API Gateway/BFF, Asymmetric JWT/JWKS, RBAC/IDOR, mTLS, Circuit Breakers, Crypto-Shredding |
| [ADR-007: Data Storage, CQRS, Caching & Tech Selection](./adrs/ADR-007.md) | **Accepted** | Polyglot DB-per-Service (PostgreSQL, Redis, OpenSearch, S3+CDN, WORM, OLAP) & Apache Kafka |
| [ADR-008: Observability, SRE & Zero-Downtime CI/CD](./adrs/ADR-008.md) | **Accepted** | OpenTelemetry 3 pillars, RED/USE/Saga SLOs, Canary rollouts, Expand-Contract migrations, Chaos/Contract CI |

---

## 3. Core Architecture Diagrams

To keep the repository overview clean and scannable, flagship views are shown directly below while deep-dive security, concurrency, payment, ERD, and SRE views expand on click. **Click any diagram (or its Full-Page Vector View link) to inspect at infinite zoom with zero edge clipping** (full catalog: [Architecture Diagrams](./docs/architecture-diagrams.md)).

### 3.1 C4 Level 2 — Container & Microservices Architecture

<p align="center">
  <a href="./images/c4-container-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/c4-container-architecture.svg" alt="C4 Container Architecture Diagram" width="100%" />
  </a>
  <br />
  <em>C4 Level 2 Container &amp; 11-Microservice Topology — <a href="./images/c4-container-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

### 3.2 End-to-End Checkout, Payment, Inventory, Refund & Security Flow

<p align="center">
  <a href="./images/checkout-to-fulfillment-flow.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/checkout-to-fulfillment-flow.svg" alt="End-to-End Checkout, Payment, Inventory, Refund & Security Flow" width="100%" />
  </a>
  <br />
  <em>Complete Gated Commerce Pipeline from Cart to Fulfillment with Security Envelope, Compensation &amp; Refund Governance — <a href="./images/checkout-to-fulfillment-flow.svg">Open Full-Page Vector View ↗</a></em>
</p>

<details>
<summary><strong>Expand: C4 Level 1 — System Context Diagram</strong></summary>

<p align="center">
  <a href="./images/c4-system-context.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/c4-system-context.svg" alt="C4 System Context Diagram" width="100%" />
  </a>
  <br />
  <em>C4 Level 1 System Context — <a href="./images/c4-system-context.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

<details>
<summary><strong>Expand: Actor Use Case &amp; Zero-Trust RBAC Overview</strong></summary>

<p align="center">
  <a href="./images/rbac-actors-overview.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/rbac-actors-overview.svg" alt="Actor Use Case & RBAC Overview" width="100%" />
  </a>
  <br />
  <em>5-Actor Role Boundaries &amp; Guardrails (ADR-006) — <a href="./images/rbac-actors-overview.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

<details>
<summary><strong>Expand: Orchestrated Order Saga &amp; Compensation Flow (ADR-005)</strong></summary>

<p align="center">
  <a href="./images/order-saga-flow.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/order-saga-flow.svg" alt="Orchestrated Order Saga Flow" width="100%" />
  </a>
  <br />
  <em>Gated Reservation-First Order Saga &amp; Late-Webhook Auto-Refund — <a href="./images/order-saga-flow.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

<details>
<summary><strong>Expand: Payment Security, Signed Webhooks, Timeout Reconciliation &amp; Refund Ledger (ADR-004)</strong></summary>

<p align="center">
  <a href="./images/payment-refund-reconciliation.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/payment-refund-reconciliation.svg" alt="Payment Security, Webhook Verification & Refund Architecture" width="100%" />
  </a>
  <br />
  <em>5-Point HMAC Verification, Ambiguous Timeout Reconciliation &amp; Independent Refund Ledger — <a href="./images/payment-refund-reconciliation.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

<details>
<summary><strong>Expand: Flash-Sale Inventory Concurrency &amp; Zero-Oversell Architecture (QAS-2)</strong></summary>

<p align="center">
  <a href="./images/inventory-concurrency-locking.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/inventory-concurrency-locking.svg" alt="Flash-Sale Inventory Concurrency & Zero-Oversell Architecture" width="100%" />
  </a>
  <br />
  <em>Never-Cache PostgreSQL ACID Row Locking (100 Concurrent Checkouts → 0 Oversells) — <a href="./images/inventory-concurrency-locking.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

<details>
<summary><strong>Expand: Zero-Trust AuthN, Local JWKS, RBAC, IDOR &amp; GDPR Privacy Flow (ADR-006)</strong></summary>

<p align="center">
  <a href="./images/security-zero-trust-flow.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/security-zero-trust-flow.svg" alt="Zero-Trust Authentication, RBAC, IDOR & Privacy Architecture" width="100%" />
  </a>
  <br />
  <em>Local JWKS Verification, mTLS Service IDOR Check, WORM Audit &amp; Crypto-Shredding — <a href="./images/security-zero-trust-flow.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

<details>
<summary><strong>Expand: Hybrid Event-Driven Architecture (Apache Kafka + Outbox CDC)</strong></summary>

<p align="center">
  <a href="./images/event-driven-kafka-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/event-driven-kafka-architecture.svg" alt="Hybrid Event-Driven Kafka Architecture" width="100%" />
  </a>
  <br />
  <em>Mediator + Broker Event-Driven Architecture over Apache Kafka — <a href="./images/event-driven-kafka-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

<details>
<summary><strong>Expand: 4-Layer Caching &amp; Never-Cache ACID Architecture (ADR-007)</strong></summary>

<p align="center">
  <a href="./images/caching-and-data-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/caching-and-data-architecture.svg" alt="Multi-Layer Caching and Polyglot Data Architecture" width="100%" />
  </a>
  <br />
  <em>L1–L4 Read Scaling + Strict Never-Cache ACID Boundary — <a href="./images/caching-and-data-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

<details>
<summary><strong>Expand: Simplified Bounded-Context Domain ERD (Database-per-Service)</strong></summary>

<p align="center">
  <a href="./images/bounded-context-erd.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/bounded-context-erd.svg" alt="Simplified Bounded-Context Domain ERD" width="100%" />
  </a>
  <br />
  <em>8 Isolated Service-Owned Schemas Linked via Opaque IDs Only — <a href="./images/bounded-context-erd.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

<details>
<summary><strong>Expand: CI/CD Quality Gates, OpenTelemetry Observability &amp; Disaster Recovery (ADR-008)</strong></summary>

<p align="center">
  <a href="./images/observability-resilience-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/observability-resilience-architecture.svg" alt="CI/CD Quality Gates, Observability & Disaster Recovery Architecture" width="100%" />
  </a>
  <br />
  <em>Automated CI/CD Pipeline, OTel 3 Pillars, QAS-3 Circuit Breakers &amp; QAS-6 Multi-AZ PITR — <a href="./images/observability-resilience-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

<details>
<summary><strong>Expand: Hybrid Architecture Pattern Synergy</strong></summary>

<p align="center">
  <a href="./images/architecture-pattern-synergy.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/architecture-pattern-synergy.svg" alt="Hybrid Architecture Pattern Synergy" width="100%" />
  </a>
  <br />
  <em>How Mediator EDA, Broker Kafka, CQRS Caching &amp; Microkernel Plug-ins Offset Microservices Trade-offs — <a href="./images/architecture-pattern-synergy.svg">Open Full-Page Vector View ↗</a></em>
</p>

</details>

---

## 4. End-to-End Architecture & Technology Stack

Full rationale, alternatives evaluated, and per-service stack mapping are documented in **[Architecture & Technology Stack](./docs/tech-stack.md)**.

<p align="center">
  <a href="./images/tech-stack-blueprint.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/tech-stack-blueprint.svg" alt="End-to-End Architecture and Technology Stack Blueprint" width="100%" />
  </a>
  <br />
  <em>7-Layer Production Stack Blueprint (SRS v3.3 &amp; ADR-001–ADR-008) — <a href="./images/tech-stack-blueprint.svg">Open Full-Page Vector View ↗</a></em>
</p>

| Stack Layer | Chosen Technologies | Core Architectural Purpose |
|---|---|---|
| **L1 · Frontend & Edge** | **Next.js 15 / React 19 (TypeScript)** · Tailwind CSS · **CloudFront / Cloudflare CDN** | Responsive Storefront & Admin Portal; ~15ms edge media delivery; provider-hosted PCI-minimized payment fields |
| **L2 · API Gateway / BFF** | **Kong / Envoy** · TLS 1.3 · Local JWKS · Redis Rate Limit | Single zero-trust perimeter (`/storefront`, `/admin`, `/webhooks`), `Idempotency-Key`, zero auth SPOF ([ADR-006](./adrs/ADR-006.md)) |
| **L3 · Microservices (11)** | **NestJS (Node.js 22 / TS)** · **Spring Boot 3 (Java 21) / Go** · OpenAPI 3.1 · gRPC/mTLS | Domain autonomy & Phase 1 (4 units) → Phase 2 (11 services) rollout; Resilience4j Circuit Breakers & Bulkheads ([ADR-001](./adrs/ADR-001.md)) |
| **L4 · Event Streaming** | **Apache Kafka (KRaft)** · **Debezium CDC** · **Schema Registry (Avro/JSON)** | Mandatory Transactional Outbox (zero dual-writes), `orderId` ordering, `BACKWARD` schema checks, Retry/DLT ([ADR-002](./adrs/ADR-002.md)) |
| **L5 · Polyglot DB & Cache** | **PostgreSQL 16+** · **Redis 7+ Cluster** · **OpenSearch** · **S3 + Object Lock** · **ClickHouse** | ACID zero-oversell core, `< 2ms` Cart/L3 Cache, `< 100ms` CQRS search, immutable WORM Audit, isolated OLAP BI ([ADR-007](./adrs/ADR-007.md)) |
| **L6 · Security & Privacy** | **Keycloak / OIDC (`RS256`/`EdDSA`)** · **Vault / Cloud KMS** · **Linkerd / Istio mTLS** | 4-role RBAC + IDOR checks, encrypted internal hops, per-user KMS Crypto-Shredding for GDPR erasure ([ADR-006](./adrs/ADR-006.md)) |
| **L7 · Observability & CI/CD** | **OpenTelemetry** (Prometheus, Tempo, Loki) · **Docker / Kubernetes** · **GitHub Actions** · **Flyway** | W3C tracing across HTTP + Kafka, P1 Saga/DLT alerts, Canary releases, Expand-Contract DB migrations, k6/Chaos CI ([ADR-008](./adrs/ADR-008.md)) |

---

## 5. Unified Domain Lifecycle Diagrams

Every critical domain state transition is modeled explicitly, guarded by Optimistic Concurrency Control (`version`), signed webhooks, TTL sweeps, and idempotent Saga compensations ([ADR-004](./adrs/ADR-004.md), [ADR-005](./adrs/ADR-005.md)):

<p align="center">
  <a href="./images/system-lifecycles.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="./images/system-lifecycles.svg" alt="Unified Domain Lifecycle State Models" width="100%" />
  </a>
  <br />
  <em>Unified Domain Lifecycle State Models (Order, Payment, Inventory, Promotion &amp; Shipping) — <a href="./images/system-lifecycles.svg">Open Full-Page Vector View ↗</a></em>
</p>

- **Order Lifecycle (10 States — ADR-005):** `PENDING` → `AWAITING_PAYMENT` → `CONFIRMED` → `PROCESSING` → `SHIPPED` → `DELIVERED` → `COMPLETED` *(Failure / Recovery: `CANCELLATION_PENDING` → `CANCELLED`, and `COMPENSATION_REQUIRED`)*.
- **Payment & Refund Lifecycle (ADR-004):** `CREATED` → `PENDING` → `AUTHORIZED` → `SUCCEEDED` → `PARTIALLY_REFUNDED` / `REFUNDED` *(Non-captured: `FAILED`, `CANCELLED`, `VOIDED` — verified strictly via signed provider webhooks)*.
- **Inventory Reservation Lifecycle (ADR-005):** `AVAILABLE` → `RESERVED` *(15m TTL, atomic `available >= qty`)* → `COMMITTED` *(on `OrderConfirmed`)* or `RELEASED` / `EXPIRED` → back to `AVAILABLE`.
- **Shipment & Promotion Quota Lifecycles (ADR-003 & ADR-005):** Shipments trigger **only after `OrderConfirmed`** (`CREATED → DISPATCHED → DELIVERED`); promotion caps reserve atomically (`QUOTA_RESERVED → REDEEMED`) and roll back (`QUOTA_RELEASED`) on payment failure.
