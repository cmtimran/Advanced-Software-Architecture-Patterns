# Architecture Rationale: Pattern Comparison, Database Selection & Multi-Layer Caching Deep-Dive

This reference guide explains **why** the E-Commerce System adopts its **Hybrid Microservices + Event-Driven (Mediator & Broker) + CQRS + Phased Deployment** architecture, why common alternative architectural styles fall short for this domain, and how every **database** and **caching layer** is engineered for high traffic and zero financial/stock corruption.

---

## 1. Why This Architecture Wins (Architectural Pattern Trade-Off Analysis)

Every architectural style carries measurable trade-offs across six core quality dimensions: **Overall Agility, Ease of Deployment, Testability, Performance, Scalability, and Ease of Development**.

### 1.1 Comparative Pattern Scoring Matrix

| Architecture Pattern | Agility | Deployment | Testability | Performance | Scalability | Ease of Dev | Why It Alone Fails or Is Suboptimal for E-Commerce |
|---|:---:|:---:|:---:|:---:|:---:|:---:|---|
| **1. Layered (N-Tier)** | Low | Low | High | Low | Low | High | Suffers from the **Architecture Sinkhole Anti-Pattern** (pass-through layers adding overhead), monolithic deployment bottlenecks (a minor discount tweak redeploys checkout), and coarse scaling rigidity (cannot scale Product Catalog reads independently during flash sales). Often degrades into a *Big Ball of Mud*. |
| **2. Microkernel (Plug-in)** | High | High | High | High | **Low** | Low | Typically deployed as a single core unit, giving **Low Scalability** for high-concurrency web commerce. *(Instead of using it at the system level, we **embed** the Microkernel/Plug-in pattern inside `Payment Service` for interchangeable provider adapters and inside `Promotion Service` for pluggable discount/tax rules.)* |
| **3. Space-Based (In-Memory Grid)** | High | High | **Low** | High | High | Low | Removes the central database via replicated in-memory data grids (tuple spaces). While strong for extreme volatile load spikes (e.g., live auctions), it is poorly suited for traditional large-scale relational workloads with heavy operational data — making it risky and expensive for ACID order ledgers, payment reconciliation, and immutable compliance audits. |
| **4. Pure Event-Driven (Broker-Only Choreography)** | High | High | **Low** | High | High | Low | Without a central mediator, complex multi-step checkout transactions (validate price → reserve stock & coupon → pay → commit → ship) fracture across disconnected services. Compensating partial failures, handling late webhooks, or preventing unpaid shipments becomes error-prone and hard to trace. |
| **5. Pure Microservices (Sync REST-Only)** | High | High | High | **Low** | High | High | Chained synchronous HTTP calls across 11 services create **Low Performance** (distributed joins on catalog reads) and **cascading availability failures** (a slow Notification or Shipping API stalls Checkout). |
| **6. Modular Monolith** | Moderate | Moderate | High | High | **Moderate** | High | Excellent starting point for tiny teams, but lacks independent scaling of read-heavy Catalog vs. write-heavy Checkout/Inventory and cannot isolate failure blast radiuses at the process level. *(We capture its initial simplicity via **ADR-001 Phase 1: 4 coarse-grained deployable units with isolated schemas** before extracting to 11 services in Phase 2.)* |
| **Selected Hybrid: Microservices + EDA (Mediator & Broker) + CQRS/Cache + Embedded Microkernel** | **High** | **High** | **High** | **High** | **High** | **Moderate (Phased)** | **Eliminates every individual pattern's core weakness:** Microservices provide domain autonomy & targeted scaling; **Mediator EDA** (Order Saga) guarantees safe multi-step checkout & compensation; **Broker EDA** (Kafka fan-out after `OrderConfirmed`) decouples downstream services; **CQRS + Redis/CDN** fixes Microservices' Low Performance; **Embedded Microkernel** avoids external vendor lock-in; and **Phase 1→2 deployment** controls operational cost for small teams. |

### 1.2 Pattern Synergy Diagram

<p align="center">
  <a href="../images/architecture-pattern-synergy.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/architecture-pattern-synergy.svg" alt="Hybrid Architecture Pattern Synergy" width="100%" />
  </a>
  <br />
  <em>How Mediator EDA, Broker Kafka, CQRS Caching &amp; Microkernel Plug-ins Offset Microservices Trade-offs — <a href="../images/architecture-pattern-synergy.svg">Open Full-Page Vector View ↗</a></em>
</p>

<p align="center">
  <a href="../images/event-driven-kafka-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/event-driven-kafka-architecture.svg" alt="Hybrid Event-Driven Architecture" width="100%" />
  </a>
  <br />
  <em>Hybrid Mediator + Broker Event-Driven Architecture over Apache Kafka — <a href="../images/event-driven-kafka-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

---

## 2. Database Selection Deep-Dive (Polyglot Persistence — ADR-007)

No single database engine excels simultaneously at high-contention ACID inventory locks, sub-millisecond cart mutations, full-text faceted search, tamper-evident compliance logs, and columnar sales analytics. Therefore, the system enforces **Database-per-Service** with purpose-matched engines:

| Services / Domain | Selected Store | Why This Engine Wins | What Breaks With Wrong Alternatives |
|---|---|---|---|
| **Order, Payment, Inventory, Promotion, Shipping, User, Catalog (Write)** | **PostgreSQL 16+** | Full ACID transactions; row-level locks (`SELECT FOR UPDATE`) and Optimistic Concurrency Control (`version`); atomic conditional updates (`UPDATE stock SET available = available - qty WHERE available >= qty`) guaranteeing **zero overselling**; unique constraints for financial idempotency; native WAL logical replication for **Debezium CDC Mandatory Transactional Outbox**; JSONB for flexible product attributes. | **MongoDB / Document NoSQL:** High-contention multi-document transactions across inventory reservations, outbox rows, and financial ledgers add latency and lock conflicts. **Single Shared MySQL/PG:** Violates service autonomy, causes cross-table lock contention, and breaks independent schema evolution. |
| **Product Catalog Search & Filter (CQRS Read Store)** | **OpenSearch / Elasticsearch** | Inverted-index full-text search, typo tolerance, relevance scoring, faceted filtering (category, price range, attributes), and sorting across a denormalized document combining `Product + Base Price + Availability Badge + Active Discount` in `< 100ms`. | **PostgreSQL `ILIKE '%keyword%'` + Sync Joins:** Triggers full table scans and N+1 network hops across Catalog, Inventory, and Promotion — violating SRS NFR-1.3 (`< 2s`) under flash-sale load. |
| **Shopping Cart, Rate Limit, Idempotency & Hot Cache** | **Redis 7+ Cluster** | Sub-millisecond (`< 2ms`) in-memory operations; native `HASH` data structures for cart items; native key TTLs for guest cart expiration; **Atomic Lua Scripts** for distributed Token-Bucket rate limiting and `Idempotency-Key` locking. Registered user carts persist asynchronously to PostgreSQL (SRS FR-3.10). | **PostgreSQL-only Cart & Rate Limiting:** Every storefront request and cart click hammers transactional disk IOPS and exhausts DB connection pools during peak traffic. |
| **Audit Service (Compliance)** | **PostgreSQL (Append-Only WORM) + S3 Object Lock** | Application DB credentials have `INSERT`/`SELECT` only (zero `UPDATE`/`DELETE` privileges); immutable S3 Object Lock archival satisfies tamper-proof requirements (SRS FR-10.7); pairs cleanly with KMS Crypto-Shredding for GDPR erasure. | **Storing Audit Logs in Operational/OLAP DBs:** Compromised app roles or schema cleanup jobs can alter or erase legal audit trails. |
| **Reporting & Analytics Service** | **ClickHouse (or Isolated OLAP Store)** | Columnar storage compresses and aggregates millions of order/payment rows in milliseconds for sales, inventory turnover, and revenue dashboards without touching live checkout databases. | **Running BI Queries on Live Order/Payment PostgreSQL:** Heavy `GROUP BY` and range scans lock buffers and degrade live customer checkout latency. |
| **Product Images & Media** | **S3-Compatible Object Storage + Edge CDN** | Virtually infinite durability, pre-signed direct uploads (zero binary traffic through backend pods), MIME/malware validation pipeline (SRS NFR-3.7), and global CDN edge caching. | **Database BLOBs or Local Disk:** Bloats DB backups/RAM and breaks stateless horizontal container autoscaling. |

---

## 3. Multi-Layer Caching Strategy & Failure Defenses

<p align="center">
  <a href="../images/caching-and-data-architecture.svg" title="Open Full-Page Vector Diagram (Infinite Zoom)">
    <img src="../images/caching-and-data-architecture.svg" alt="Multi-Layer Caching & Polyglot Data Architecture" width="100%" />
  </a>
  <br />
  <em>4-Layer Read Caching &amp; Strict Never-Cache ACID Boundary (ADR-007) — <a href="../images/caching-and-data-architecture.svg">Open Full-Page Vector View ↗</a></em>
</p>

### 3.1 Why Redis 7+ Cluster Beats Alternatives

| Cache Technology | Pros | Why Selected / Rejected |
|---|---|---|
| **Local In-Memory Cache (Caffeine / Process RAM)** | Nanosecond latency, zero network hop. | **Used only for immutable/slow-changing metadata** (JWKS public keys at API Gateway). Rejected for Cart/Product cache because multi-instance pods diverge (stale inconsistencies) and cold-start on every deployment. |
| **Memcached** | Fast multi-threaded key-value strings. | **Rejected:** Lacks complex data types (`HASH` for carts), persistence/replication, Pub/Sub invalidation, and Atomic Lua scripting needed for Token-Bucket rate limiting and idempotency locks. |
| **Redis 7+ Cluster (Selected)** | `< 2ms` latency, `HASH`/`SET`/Sorted Sets, Atomic Lua scripts, Multi-AZ replication/Sentinel HA, TTL + Jitter. | **Selected** as the unified L3 distributed cache, Cart store, Rate-Limit store, Idempotency cache, and emergency JWT `jti` denylist. |

### 3.2 Four-Layer Caching Hierarchy

1. **L1 — Browser & Edge CDN Cache:** Serves validated product images, thumbnails, and static storefront JS/CSS bundles (`Cache-Control: public, max-age=31536000, immutable` for versioned media assets) with ~10–30ms latency.
2. **L2 — API Gateway / BFF Edge Cache:** Caches `/.well-known/jwks.json` public signing keys locally (eliminating User Service SPOF) and enforces Redis-backed distributed rate limiting.
3. **L3 — Redis 7+ Cluster (Application Cache):**
   - **Cache-Aside + Event-Driven Invalidation:** Hot product detail payloads, category pages, and active promotion summaries are cached with **60–300s safety TTLs** and actively invalidated when `ProductChanged` or `PromotionChanged` events arrive from Kafka.
   - **Write-Through / Async-Backed Carts:** Active shopping carts live in Redis `HASH` keys (`cart:{userId}` / `cart:guest:{sessionId}`).
4. **L4 — OpenSearch CQRS Read Store:** Absorbs complex search, filtering, and sorting misses so transactional PostgreSQL databases receive near-zero browsing traffic.

### 3.3 Classic Caching Failure Defenses

| Failure Mode | What Happens Without Protection | Our Architectural Defense |
|---|---|---|
| **Cache Stampede (Thundering Herd)** | A flash-sale product's Redis key expires and 2,000 concurrent users simultaneously slam OpenSearch/PostgreSQL. | **Single-Flight (Request Coalescing) / Distributed Mutex Lock** (`SET lock:prod:{id} NX EX 5`) so only 1 request recomputes while peers await/serve stale-while-revalidate, plus **±15% Randomized TTL Jitter**. |
| **Cache Penetration** | Bots query millions of non-existent product IDs (`/products/invalid-999999`), bypassing Redis and overloading the backend. | **Short-TTL Null Caching (30s)** for missing IDs + **Bloom Filter** at the Catalog read edge rejecting non-existent IDs in memory. |
| **Cache Avalanche** | Large batches of keys expire at the exact same second or a Redis shard fails, cascading into backend collapse. | **Staggered TTLs**, Multi-AZ Redis Cluster HA, and **Circuit Breaker + Graceful Fallback** to OpenSearch read replicas. |

### 3.4 Strict "NEVER-CACHE" Zones (Financial & Inventory Safety)

The following operations MUST **bypass all caches** and execute against authoritative PostgreSQL ACID stores:
- **Inventory Stock Deduction & Reservation during Checkout** (prevents overselling under concurrent flash-sale checkouts — SRS FR-6.5).
- **Live Authoritative Base Price Verification at Checkout** (prevents BR-3 price-drift exploits).
- **Payment Status Verification, Webhook State Transitions & Refunds** (authoritative Payment PostgreSQL + signed provider webhook — SRS FR-5.5).
- **Administrative / Privileged Authorization Checks** (always validates token signature + Redis `jti` revocation list).

---

## 4. Related Documents

- [Software Requirements Specification (SRS v3.3)](../Software%20Requirements%20Specification.md)
- [Architecture Diagrams (C4, EDA, Caching & Saga)](./architecture-diagrams.md)
- [API & Kafka Event Contract Catalog](./api-and-event-contracts.md)
- [ADR-001](../adrs/ADR-001.md) through [ADR-008](../adrs/ADR-008.md)
