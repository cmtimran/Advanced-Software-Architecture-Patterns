# Architecture & Technology Stack Specification

This specification defines the complete 7-layer **Architecture & Technology Stack** for the E-Commerce System, directly implementing [SRS v3.3](../Software%20Requirements%20Specification.md) and [ADR-001](../adrs/ADR-001.md) through [ADR-008](../adrs/ADR-008.md).

<p align="center">
  <a href="../images/tech-stack-blueprint.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/tech-stack-blueprint.svg" alt="End-to-End Architecture and Technology Stack Blueprint" width="100%" />
  </a>
  <br />
  <em>7-Layer Production Architecture &amp; Technology Stack Blueprint — <a href="../images/tech-stack-blueprint.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 1. Seven-Layer Technology Stack Matrix

| Layer | Component | Selected Technology | Alternatives Evaluated | Rationale & Governing ADR |
|---|---|---|---|---|
| **L1 · Frontend & Edge** | Customer Storefront & Admin Portal | **Next.js 15 + React 19 (TypeScript) + Tailwind CSS** | Angular, Vue/Nuxt, Server-Rendered MPA | SSR/ISR for SEO & fast storefront load (`< 2s`), shared TypeScript contracts, mobile-responsive UI (SRS Sec 3.1). |
| **L1 · Edge Media** | Static Assets & Product Images | **CloudFront / Cloudflare CDN + S3 Object Storage** | Local server disk, DB BLOBs | ~15ms edge caching, pre-signed validated uploads (SRS NFR-3.7), zero binary load on backend pods ([ADR-007](../adrs/ADR-007.md)). |
| **L2 · Edge Ingress** | API Gateway / BFF | **Kong / Envoy API Gateway** | Direct client-to-service HTTP | Single TLS 1.3 perimeter, separate `/storefront`, `/admin`, `/webhooks` surfaces, local JWKS validation, Redis rate limiting ([ADR-006](../adrs/ADR-006.md)). |
| **L3 · Core Services** | Business Microservices (11 Logical, Ph 1→2) | **TypeScript (NestJS / Node.js 22)** & **Java 21 (Spring Boot 3) / Go** for ACID Core | Single-language monolith | Strong typing, OpenAPI 3.1 contract generation, mature Kafka/PostgreSQL/Resilience4j/OTel ecosystems ([ADR-001](../adrs/ADR-001.md), [ADR-003](../adrs/ADR-003.md)). |
| **L3 · Internal RPC** | Sync Service Calls & Resilience | **HTTP/2 REST or gRPC over mTLS + Resilience4j / opossum** | Unbounded sync REST | Strict timeouts, jittered retries (idempotent paths only), Circuit Breakers & Bulkhead isolation ([ADR-006](../adrs/ADR-006.md)). |
| **L4 · Messaging** | Event Streaming Backbone | **Apache Kafka (KRaft / Managed)** | RabbitMQ, AWS SQS/SNS | Native `orderId`/`productId` partition ordering, durable log replay for CQRS/OLAP rebuilds, high flash-sale throughput ([ADR-002](../adrs/ADR-002.md), [ADR-007](../adrs/ADR-007.md)). |
| **L4 · Outbox & Contracts** | Reliable Publishing & Governance | **Debezium CDC + Confluent Schema Registry (Avro / JSON)** | Dual-write `db.save(); kafka.send()` | Streams PostgreSQL WAL atomically (zero dual-writes) and enforces `BACKWARD` schema compatibility ([ADR-002](../adrs/ADR-002.md)). |
| **L5 · Core OLTP DB** | ACID Transactional Persistence | **PostgreSQL 16+** *(Database-per-Service)* | MongoDB, Single Shared MySQL | Strict ACID, OCC (`version`), atomic `available >= qty` (0% oversell), unique idempotency constraints, PITR WAL ([ADR-007](../adrs/ADR-007.md)). |
| **L5 · Cache & Cart** | Distributed L3 Cache & Session Cart | **Redis 7+ Cluster** | Memcached, Local RAM Cache | `< 2ms` latency, `HASH` carts + guest TTL, Atomic Lua Token-Bucket rate limit, Single-Flight anti-stampede ([ADR-007](../adrs/ADR-007.md)). |
| **L5 · Search (CQRS)** | Storefront Search, Filter & Sort | **OpenSearch / Elasticsearch** | PostgreSQL `ILIKE` + Sync Joins | `< 100ms` full-text search, typo tolerance & facets on denormalized `Product + Stock + Promo` docs ([ADR-007](../adrs/ADR-007.md)). |
| **L5 · Audit & BI** | Immutable Compliance & Analytics | **Append-Only PG + S3 Object Lock (Audit)** & **ClickHouse (OLAP)** | Single operational DB | Tamper-evident WORM logs (SRS FR-10.7) isolated from heavy columnar BI aggregations (SRS FR-10.8) ([ADR-003](../adrs/ADR-003.md), [ADR-007](../adrs/ADR-007.md)). |
| **L6 · Security & Privacy** | Identity, Secrets & Internal Encryption | **Keycloak / OIDC (`RS256`/`EdDSA`), Vault / Cloud KMS, Linkerd / Istio mTLS** | Stateful session DB, Shared `HS256` secret | Local JWKS eliminates auth SPOF; KMS enables per-user GDPR Crypto-Shredding without mutating WORM logs ([ADR-006](../adrs/ADR-006.md)). |
| **L7 · Observability** | Logs, Metrics, Traces & Alerting | **OpenTelemetry + Prometheus + Grafana Tempo + Loki + Alertmanager** | Ad-hoc console logs | End-to-end `correlationId` / `traceparent` across HTTP & Kafka; P1 alerts on `COMPENSATION_REQUIRED` & `*.dlt` ([ADR-008](../adrs/ADR-008.md)). |
| **L7 · DevSecOps & CI/CD** | Containers, Migrations & Testing | **Docker, Kubernetes (Multi-AZ), Terraform, GitHub Actions, Flyway, Testcontainers, k6, Pact, Trivy** | Manual VM deploys, Big-Bang SQL drops | Zero-downtime Canary rollouts, Expand-Contract DB migrations, automated Schema/IDOR/Concurrency/Chaos CI gates ([ADR-008](../adrs/ADR-008.md)). |

---

## 2. Service-to-Stack Mapping (All 11 Logical Microservices)

| Microservice | Phase 1 Unit | Primary Data Store(s) | Sync / Async Interface | Key Patterns & Resilience |
|---|---|---|---|---|
| **User & Authentication** | Unit 1 (Edge) | PostgreSQL 16+ · Redis (`jti` denylist) · KMS | REST (`/auth/*`, JWKS) · Local WAL → Kafka | Asymmetric JWT (`RS256`/`EdDSA`), Argon2id, Crypto-Shredding |
| **Product Catalog** | Unit 2 (Storefront) | PostgreSQL 16+ · OpenSearch · Redis · S3/CDN | REST (Read/Admin) · Kafka Outbox & CQRS Sync | CQRS Read Projection, Single-Flight Cache, Media Validation |
| **Shopping Cart** | Unit 2 (Storefront) | Redis 7+ (`HASH` + TTL) · PostgreSQL Backup | REST (`/cart/*`) · Consumes `OrderConfirmed` | Write-Through/Async-Backed Cart, Idempotent Clear |
| **Promotion** | Unit 2 (Storefront) | PostgreSQL 16+ (`outbox_events`) | Kafka Commands/Events (`promotion.*.v1`) | Atomic Quota Cap (`usage < max`), Saga Rollback, Embedded Rules |
| **Order Management** | Unit 3 (ACID Core) | PostgreSQL 16+ (`outbox_events`) | REST (`/checkout`, `/orders`) · Kafka Saga | **Mediator Saga Orchestrator**, 10-State OCC (`version`), Price Lock |
| **Inventory** | Unit 3 (ACID Core) | PostgreSQL 16+ (`outbox_events`) | Kafka (`inventory.*.v1`, `catalog.sync.v1`) | **Never-Cache Zone**, Atomic `available >= qty`, 15m TTL Sweep |
| **Payment** | Unit 3 (ACID Core) | PostgreSQL 16+ (`outbox_events`) | Internal mTLS API · Signed Webhooks · Kafka | **Embedded Microkernel Adapter**, Circuit Breaker, Auto-Refund |
| **Shipping** | Unit 4 (Async) | PostgreSQL 16+ (`outbox_events`) | Consumes `OrderConfirmed` · Carrier Webhooks | Strictly Post-Confirmation, Circuit Breaker, Tracking Projection |
| **Notification** | Unit 4 (Async) | PostgreSQL 16+ | Consumes `order/payment/shipping` events | Non-Blocking Retry Topics (`1m→5m→30m`) + DLT, 0% Checkout Impact |
| **Audit Service** | Unit 4 (Async) | Append-Only PostgreSQL · S3 Object Lock | Consumes `audit.security.v1` & domain events | Tamper-Evident WORM (`INSERT`/`SELECT` only), PII-Minimized |
| **Reporting & Analytics** | Unit 4 (Async) | ClickHouse / Isolated OLAP Store | Consumes domain events (Kafka Replay) | Columnar BI Dashboards, Zero Load on Live Checkout DBs |

---

## 3. Environment, CI/CD & Resilience Topology

<p align="center">
  <a href="../images/observability-resilience-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/observability-resilience-architecture.svg" alt="CI/CD Quality Gates, Observability & Disaster Recovery Architecture" width="100%" />
  </a>
  <br />
  <em>Local → GitHub Actions CI → Staging Load/Chaos → Multi-AZ Canary Rollout, OpenTelemetry 3 Pillars &amp; Disaster Recovery (ADR-008) — <a href="../images/observability-resilience-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 4. Related Documents

- [README](../README.md) — Project overview & diagram gallery
- [Software Requirements Specification (SRS v3.3)](../Software%20Requirements%20Specification.md) — Requirements, QAS & RTM
- [Architecture Rationale](./architecture-rationale.md) — Pattern trade-offs, DB & Caching deep-dive
- [API & Event Contracts](./api-and-event-contracts.md) — REST envelopes & Kafka topic catalog
- [Architecture Diagrams](./architecture-diagrams.md) — Full C4, Lifecycle, EDA, Caching & Saga diagrams
