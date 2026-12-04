# Advanced Software Architecture Patterns — E-Commerce System

## 1. Project Overview

This repository documents the **ISO/IEC/IEEE 29148:2018** Software Requirements Specification (**SRS v3.2**), **8 Accepted Architecture Decision Records (ADR-001–ADR-008)**, comparative architectural pattern trade-off analysis, API/Kafka event contracts, 5 visual architecture diagrams, and an executive **13-slide presentation deck** for a production-grade **E-Commerce System**.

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
| [Software Requirements Specification (SRS v3.2)](./Software%20Requirements%20Specification.md) | **Baseline v3.2** | ISO/IEC/IEEE 29148:2018, List of Figures (10 Figures), MoSCoW, RBAC Matrix, QAS, Verification Plan, ERD & RTM |
| [Architecture Presentation Deck (13 Slides)](./E-Commerce%20System%20Architecture%20Patterns.pptx) | **Final Deck** | Minimalist executive PPTX covering Pattern Trade-Offs, 11 Services, Saga, State Machines, DBs, Caching & Zero-Trust |
| [Architecture Rationale (Patterns, DB & Caching)](./docs/architecture-rationale.md) | **Current** | 5-pattern trade-off scoring, Polyglot DB rationale, 4-Layer Redis/CDN caching & Never-Cache Zones |
| [API & Kafka Event Contract Catalog](./docs/api-and-event-contracts.md) | **Current** | REST response envelopes, external endpoint catalog, Kafka topic specs, partition keys & retry/DLT policies |
| [Architecture Diagrams (C4, EDA, Caching & Saga)](./docs/architecture-diagrams.md) | **Current** | All 5 production SVG diagrams + GitHub-native Mermaid models |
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

### 3.1 C4 Level 1 — System Context

![C4 System Context Diagram](./images/c4-system-context.svg)

### 3.2 C4 Level 2 — Container & Microservices Topology

![C4 Container Architecture Diagram](./images/c4-container-architecture.svg)

### 3.3 Hybrid Event-Driven Architecture (Mediator + Broker over Kafka)

![Hybrid Event-Driven Kafka Architecture](./images/event-driven-kafka-architecture.svg)

### 3.4 Multi-Layer Caching & Polyglot Data Architecture

![Multi-Layer Caching and Polyglot Data Architecture](./images/caching-and-data-architecture.svg)

### 3.5 Orchestrated Order Saga & Compensation Flow

![Orchestrated Order Saga Flow](./images/order-saga-flow.svg)

---

## 4. Database & Caching Quick Reference Matrix

| Layer / Domain | Technology | Role & Why Selected |
|---|---|---|
| **Core Transactional Services** *(Order, Payment, Inventory, Promo, User, Catalog Write, Shipping, Notification)* | **PostgreSQL 16+** *(Database-per-Service)* | Strict ACID, `SELECT FOR UPDATE` / OCC (`version`), atomic `available >= qty` (0% oversell), Debezium WAL Outbox CDC |
| **Catalog Search & Filter (CQRS)** | **OpenSearch / Elasticsearch** | Sub-100ms full-text search, facets & sorting joining Product + Stock Badge + Promo async (zero distributed joins) |
| **L3 Cache, Cart, Rate Limit & Idempotency** | **Redis 7+ Cluster** | `< 2ms` latency, `HASH` carts + TTL, Atomic Lua Token-Bucket rate limiting, Single-Flight anti-stampede defense |
| **L1 Media & Static Assets** | **S3 Object Storage + Edge CDN** | Validated product images via pre-signed URLs; zero binary load on backend pods |
| **Immutable Audit Trail** | **Append-Only PostgreSQL + S3 Object Lock** | Tamper-evident WORM compliance (SRS FR-10.7) paired with KMS Crypto-Shredding for GDPR erasure |
| **Operational BI & Sales Reports** | **ClickHouse / Isolated OLAP Store** | Fast columnar sales/inventory aggregations with zero query load on live checkout PostgreSQL |
| **Event Backbone** | **Apache Kafka + Schema Registry** | Partition-key ordering (`orderId`/`productId`), durable log replay, `BACKWARD` schema governance, Retry/DLT topics |

---

## 5. Unified Lifecycle State Models

- **Canonical 10-State Order Machine (SRS v3.0 & ADR-005):** `PENDING` → `AWAITING_PAYMENT` → `CONFIRMED` → `PROCESSING` → `SHIPPED` → `DELIVERED` → `COMPLETED` *(Compensation/Recovery: `CANCELLATION_PENDING` → `CANCELLED`, and `COMPENSATION_REQUIRED`)*.
- **Payment States (ADR-004):** `CREATED` → `PENDING` → `AUTHORIZED` / `SUCCEEDED` / `FAILED` / `CANCELLED` / `VOIDED` *(with independent `PARTIALLY_REFUNDED` / `REFUNDED` tracking)*.
- **Inventory Reservation States (ADR-005):** `AVAILABLE` → `RESERVED` (TTL) → `COMMITTED` (on `OrderConfirmed`) or `RELEASED` / `EXPIRED`.
