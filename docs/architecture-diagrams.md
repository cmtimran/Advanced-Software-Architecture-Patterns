# E-Commerce System — Architecture Diagrams Catalog

This catalog provides all **15 official zoom-safe Light vector SVG architecture models** referenced by [SRS v3.3](../Software%20Requirements%20Specification.md), [Architecture Rationale](./architecture-rationale.md), [Architecture & Technology Stack](./tech-stack.md), and [ADR-001](../adrs/ADR-001.md) through [ADR-008](../adrs/ADR-008.md).

> **Smart Full-Page & Infinite Zoom Tip:** Click any diagram image (or its **Open Full-Page Vector View ↗** link) to open the standalone SVG in full-screen vector mode with safe outer breathing margins and zero clipping at 400%+ zoom.

### Quick Diagram Index
1. [C4 Level 1 — System Context](#1-c4-level-1--system-context-diagram)
2. [Actor Use Case & Zero-Trust RBAC Overview](#2-actor-use-case--zero-trust-rbac-overview)
3. [C4 Level 2 — Container & Microservices Architecture](#3-c4-level-2--container--microservices-architecture)
4. [End-to-End Checkout, Payment, Inventory, Refund & Security Flow](#4-end-to-end-checkout-payment-inventory-refund--security-flow)
5. [Orchestrated Order Saga & Compensation Flow (ADR-005)](#5-orchestrated-order-saga--compensation-flow-adr-005)
6. [Payment Security, Signed Webhooks, Reconciliation & Refund Ledger (ADR-004)](#6-payment-security-signed-webhooks-reconciliation--refund-ledger-adr-004)
7. [Flash-Sale Inventory Concurrency & Zero-Oversell Architecture (QAS-2)](#7-flash-sale-inventory-concurrency--zero-oversell-architecture-qas-2)
8. [Zero-Trust AuthN, Local JWKS, RBAC, IDOR & Privacy Architecture (ADR-006)](#8-zero-trust-authn-local-jwks-rbac-idor--privacy-architecture-adr-006)
9. [Unified Domain Lifecycle State Models (ADR-004 & ADR-005)](#9-unified-domain-lifecycle-state-models-adr-004--adr-005)
10. [Hybrid Event-Driven Architecture (Apache Kafka + Outbox CDC)](#10-hybrid-event-driven-architecture-apache-kafka--outbox-cdc)
11. [Multi-Layer Caching & Polyglot Data Architecture (ADR-007)](#11-multi-layer-caching--polyglot-data-architecture-adr-007)
12. [Simplified Bounded-Context Domain ERD (Database-per-Service)](#12-simplified-bounded-context-domain-erd-database-per-service)
13. [End-to-End Architecture & 7-Layer Technology Stack Blueprint](#13-end-to-end-architecture--7-layer-technology-stack-blueprint)
14. [CI/CD Quality Gates, Observability & Disaster Recovery (ADR-008)](#14-cicd-quality-gates-observability--disaster-recovery-adr-008)
15. [Hybrid Architecture Pattern Synergy](#15-hybrid-architecture-pattern-synergy)

---

## 1. C4 Level 1 — System Context Diagram

<p align="center">
  <a href="../images/c4-system-context.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/c4-system-context.svg" alt="C4 System Context Diagram" width="100%" />
  </a>
  <br />
  <em>C4 Level 1 System Context showing all five user roles, the E-Commerce Platform, and external providers — <a href="../images/c4-system-context.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 2. Actor Use Case & Zero-Trust RBAC Overview

<p align="center">
  <a href="../images/rbac-actors-overview.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/rbac-actors-overview.svg" alt="Actor Use Case & RBAC Overview" width="100%" />
  </a>
  <br />
  <em>Five role boundaries, entry channels, permitted capabilities, and Zero-Trust guardrails (SRS Section 2.2) — <a href="../images/rbac-actors-overview.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 3. C4 Level 2 — Container & Microservices Architecture

<p align="center">
  <a href="../images/c4-container-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/c4-container-architecture.svg" alt="C4 Container Architecture Diagram" width="100%" />
  </a>
  <br />
  <em>API Gateway/BFF ingress, 11 logical business services, Database-per-Service stores, and Apache Kafka backbone — <a href="../images/c4-container-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 4. End-to-End Checkout, Payment, Inventory, Refund & Security Flow

<p align="center">
  <a href="../images/checkout-to-fulfillment-flow.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/checkout-to-fulfillment-flow.svg" alt="End-to-End Checkout, Payment, Inventory, Refund & Security Flow" width="100%" />
  </a>
  <br />
  <em>Complete gated commerce pipeline from Cart &amp; Price Lock through Atomic Reservation, Gated Payment, Fulfillment, Failure Rollbacks, Late-Webhook Auto-Refund &amp; Governance — <a href="../images/checkout-to-fulfillment-flow.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 5. Orchestrated Order Saga & Compensation Flow (ADR-005)

<p align="center">
  <a href="../images/order-saga-flow.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/order-saga-flow.svg" alt="Orchestrated Order Saga Flow" width="100%" />
  </a>
  <br />
  <em>Reservation-first Order Saga orchestration, post-confirmation fan-out, and deterministic compensation — <a href="../images/order-saga-flow.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 6. Payment Security, Signed Webhooks, Reconciliation & Refund Ledger (ADR-004)

<p align="center">
  <a href="../images/payment-refund-reconciliation.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/payment-refund-reconciliation.svg" alt="Payment Security, Webhook Verification & Refund Architecture" width="100%" />
  </a>
  <br />
  <em>PCI-minimized hosted checkout, 5-point HMAC webhook validation, ambiguous timeout reconciliation, late-webhook auto-refund, and audited refund ledger — <a href="../images/payment-refund-reconciliation.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 7. Flash-Sale Inventory Concurrency & Zero-Oversell Architecture (QAS-2)

<p align="center">
  <a href="../images/inventory-concurrency-locking.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/inventory-concurrency-locking.svg" alt="Flash-Sale Inventory Concurrency & Zero-Oversell Architecture" width="100%" />
  </a>
  <br />
  <em>Never-Cache PostgreSQL ACID row locking (100 concurrent buyers for last 1 unit → 0 oversells), 15m TTL expiry recovery, and async CQRS badge sync — <a href="../images/inventory-concurrency-locking.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 8. Zero-Trust AuthN, Local JWKS, RBAC, IDOR & Privacy Architecture (ADR-006)

<p align="center">
  <a href="../images/security-zero-trust-flow.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/security-zero-trust-flow.svg" alt="Zero-Trust Authentication, RBAC, IDOR & Privacy Architecture" width="100%" />
  </a>
  <br />
  <em>Edge TLS 1.3 + Local JWKS verification (zero auth SPOF), coarse RBAC, internal mTLS, fine-grained service IDOR check, WORM audit &amp; GDPR Crypto-Shredding — <a href="../images/security-zero-trust-flow.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 9. Unified Domain Lifecycle State Models (ADR-004 & ADR-005)

<p align="center">
  <a href="../images/system-lifecycles.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/system-lifecycles.svg" alt="Unified Domain Lifecycle State Models" width="100%" />
  </a>
  <br />
  <em>Canonical 10-State Order Machine, Payment &amp; Refund Lifecycle, Inventory Reservation TTL, Promotion Quota Rollback &amp; Post-Confirm Shipping — <a href="../images/system-lifecycles.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 10. Hybrid Event-Driven Architecture (Apache Kafka + Outbox CDC)

<p align="center">
  <a href="../images/event-driven-kafka-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/event-driven-kafka-architecture.svg" alt="Hybrid Event-Driven Kafka Architecture" width="100%" />
  </a>
  <br />
  <em>Mediator + Broker Event-Driven Architecture over Apache Kafka with Mandatory Transactional Outbox, Schema Registry &amp; Retry/DLT — <a href="../images/event-driven-kafka-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 11. Multi-Layer Caching & Polyglot Data Architecture (ADR-007)

<p align="center">
  <a href="../images/caching-and-data-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/caching-and-data-architecture.svg" alt="Multi-Layer Caching and Polyglot Data Architecture" width="100%" />
  </a>
  <br />
  <em>4-Layer Read Scaling (CDN → Gateway → Redis → OpenSearch) alongside the Strict Never-Cache PostgreSQL ACID Zone — <a href="../images/caching-and-data-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 12. Simplified Bounded-Context Domain ERD (Database-per-Service)

<p align="center">
  <a href="../images/bounded-context-erd.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/bounded-context-erd.svg" alt="Simplified Bounded-Context Domain ERD" width="100%" />
  </a>
  <br />
  <em>8 isolated service-owned database schemas linked strictly via opaque IDs (zero cross-DB foreign keys) — <a href="../images/bounded-context-erd.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 13. End-to-End Architecture & 7-Layer Technology Stack Blueprint

<p align="center">
  <a href="../images/tech-stack-blueprint.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/tech-stack-blueprint.svg" alt="End-to-End Architecture and Technology Stack Blueprint" width="100%" />
  </a>
  <br />
  <em>Complete 7-layer production technology stack aligned with ADR-001 through ADR-008 &amp; SRS v3.3 — <a href="../images/tech-stack-blueprint.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 14. CI/CD Quality Gates, Observability & Disaster Recovery (ADR-008)

<p align="center">
  <a href="../images/observability-resilience-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/observability-resilience-architecture.svg" alt="CI/CD Quality Gates, Observability & Disaster Recovery Architecture" width="100%" />
  </a>
  <br />
  <em>Automated CI/CD pipeline, OpenTelemetry 3 pillars, QAS-3 Circuit Breaker isolation &amp; QAS-6 Multi-AZ WAL PITR — <a href="../images/observability-resilience-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 15. Hybrid Architecture Pattern Synergy

<p align="center">
  <a href="../images/architecture-pattern-synergy.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/architecture-pattern-synergy.svg" alt="Hybrid Architecture Pattern Synergy" width="100%" />
  </a>
  <br />
  <em>How Mediator EDA, Broker Kafka, CQRS Caching &amp; Microkernel Plug-ins offset Microservices trade-offs — <a href="../images/architecture-pattern-synergy.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 16. Phased Deployment Roadmap (ADR-001 Section 2.1)

To avoid premature operational overhead for a small engineering team, strict logical boundaries and isolated schemas are enforced from Day 1 while physical deployment scales in two phases:

| Phase | Deployment Topology | Services Grouped (Isolated DB Schemas) |
|---|---|---|
| **Phase 1 (MVP Launch)** | **4 Coarse-Grained Deployable Units** | **Unit 1:** API Gateway + User & Auth · **Unit 2:** Catalog + Cart + Promotion · **Unit 3:** Order + Inventory + Payment · **Unit 4:** Shipping + Notify + Audit + Reporting |
| **Phase 2 (Scale-Out)** | **11 Independent Microservices** | Independent pods & autoscaling extracted per traffic bottleneck (e.g., Catalog read spikes, Inventory flash-sale locks, Payment webhook isolation) with zero schema rewrites |
