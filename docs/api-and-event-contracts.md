# API & Kafka Event Contract Catalog

This document defines the canonical synchronous REST API conventions and asynchronous Apache Kafka topic/event contracts across the E-Commerce System, aligned with [SRS v3.0](../Software%20Requirements%20Specification.md), [ADR-002](../adrs/ADR-002.md), [ADR-005](../adrs/ADR-005.md), [ADR-006](../adrs/ADR-006.md), and [ADR-007](../adrs/ADR-007.md).

---

## 1. Synchronous REST API Standards

### 1.1 Standardized Response Envelope

All synchronous endpoints exposed through the **API Gateway / BFF** return a consistent JSON envelope:

```json
// Success Response (HTTP 200 / 201 / 202)
{
  "success": true,
  "data": {
    "orderId": "ord_01JFQ8M4R9X2K7A8V3B1C6D5E4",
    "status": "PENDING"
  },
  "meta": {
    "correlationId": "corr_9f3c2b10-7b5e-4e1a-9d6a-2188e221b3a0",
    "timestamp": "2026-12-03T21:15:00Z"
  }
}

// Error Response (HTTP 400 / 401 / 403 / 404 / 409 / 422 / 429 / 503)
{
  "success": false,
  "error": {
    "code": "PRICE_DRIFT_DETECTED",
    "message": "One or more product prices changed since cart review. Please review the updated order total.",
    "details": [
      { "productId": "prod_42", "expectedPrice": 49.99, "currentPrice": 54.99 }
    ]
  },
  "meta": {
    "correlationId": "corr_9f3c2b10-7b5e-4e1a-9d6a-2188e221b3a0",
    "timestamp": "2026-12-03T21:15:00Z"
  }
}
```

> **Security Rule (ADR-006):** Production error responses NEVER leak stack traces, SQL errors, or internal container hostnames.

### 1.2 Core External API Endpoint Catalog

| Route Surface & Endpoint | Method | Allowed Roles | Idempotency-Key | Owning Service | Notes |
|---|---:|---|:---:|---|---|
| `/api/v1/storefront/auth/register` | `POST` | Public | Optional | User & Auth | Strict IP rate limit; Argon2id hashing |
| `/api/v1/storefront/auth/login` | `POST` | Public | No | User & Auth | Issues 15m `RS256`/`EdDSA` JWT + rotating refresh cookie |
| `/api/v1/storefront/products` | `GET` | Public | No | Product Catalog | Reads L3 Redis → L4 OpenSearch CQRS (`< 2s`, cursor pagination) |
| `/api/v1/storefront/products/{id}` | `GET` | Public | No | Product Catalog | Returns product, base price, CDN image URLs, stock & promo badges |
| `/api/v1/storefront/cart/items` | `POST` / `PATCH` / `DELETE` | Guest / `CUSTOMER` | No | Shopping Cart | Redis `HASH` (+ async PostgreSQL for registered users) |
| `/api/v1/storefront/checkout` | `POST` | `CUSTOMER` | **Required** | Order Management | Validates live base prices (BR-3), starts Orchestrated Saga (`202 Accepted`) |
| `/api/v1/storefront/orders` | `GET` | `CUSTOMER` | No | Order Management | Scoped strictly to `jwt.sub` (IDOR-safe) |
| `/api/v1/storefront/orders/{id}` | `GET` | `CUSTOMER` | No | Order Management | Verifies `order.customerId == jwt.sub` (`403` otherwise) |
| `/api/v1/storefront/orders/{id}/cancel` | `POST` | `CUSTOMER` | **Required** | Order Management | OCC `version` check; triggers Saga cancellation/refund |
| `/api/v1/admin/products` | `POST` / `PUT` / `PATCH` | `ADMIN` | Optional | Product Catalog | Writes PostgreSQL + Outbox; updates OpenSearch & invalidates Redis |
| `/api/v1/admin/inventory/{productId}` | `PATCH` | `ADMIN` | **Required** | Inventory | Audited stock adjustment (SRS FR-6.7) |
| `/api/v1/admin/promotions` | `POST` / `PATCH` | `ADMIN` | Optional | Promotion | Manages coupon rules & caps; triggers CQRS promo sync |
| `/api/v1/admin/orders` | `GET` | `ADMIN`, `SUPPORT` | No | Order Management | Filtered operational view; `SUPPORT` is read-only |
| `/api/v1/admin/orders/{id}/refund` | `POST` | `ADMIN` | **Required** | Payment | Audited refund initiation via Payment Service |
| `/api/v1/admin/audit-logs` | `GET` | `ADMIN`, `OPERATOR` | No | Audit | Read-only immutable compliance search (SRS FR-10.6–10.7) |
| `/api/v1/admin/reports/{type}` | `GET` | `ADMIN` | No | Reporting & Analytics | Queries isolated ClickHouse/OLAP store |
| `/webhooks/v1/payments/{provider}` | `POST` | Signed Provider | Provider Event ID | Payment | Verifies HMAC signature + 5-min timestamp replay check |
| `/webhooks/v1/shipping/{carrier}` | `POST` | Signed Carrier | Carrier Event ID | Shipping | Verifies carrier signature; advances order to `SHIPPED`/`DELIVERED` |

---

## 2. Asynchronous Apache Kafka Event Contracts

### 2.1 Standard Event Envelope (Enforced via Schema Registry)

Every event published through a service's **mandatory Transactional Outbox** conforms to this versioned envelope (`BACKWARD` compatibility enforced in Schema Registry):

```json
{
  "eventId": "evt_01JFQ8N9W2M5R4T8Y1U3I6O9P0",
  "eventType": "OrderConfirmed",
  "eventVersion": 1,
  "occurredAt": "2026-12-03T21:16:12.410Z",
  "producer": "order-management-service",
  "correlationId": "corr_9f3c2b10-7b5e-4e1a-9d6a-2188e221b3a0",
  "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
  "aggregateType": "Order",
  "aggregateId": "ord_01JFQ8M4R9X2K7A8V3B1C6D5E4",
  "payload": {
    "orderId": "ord_01JFQ8M4R9X2K7A8V3B1C6D5E4",
    "customerId": "usr_01J9K2M3N4P5Q6R7S8T9V0W1X2",
    "currency": "EUR",
    "totalAmount": 129.90,
    "paymentTransactionId": "pay_01JFQ8N2A1B2C3D4E5F6G7H8I9",
    "reservationId": "res_01JFQ8M8Z9Y8X7W6V5U4T3S2R1"
  }
}
```

> **PII Minimization Rule (ADR-006):** Payloads carry opaque IDs (`customerId`, `orderId`) instead of raw customer emails, phone numbers, or card details. Services requiring delivery addresses or emails resolve tokenized references via authorized internal APIs.

### 2.2 Canonical Kafka Topic Catalog

| Kafka Topic | Partition Key | Producer(s) | Consumer Group(s) | Retention / Mode | Retry & DLT Topics |
|---|---|---|---|---|---|
| `order.events.v1` | `orderId` | Order Management | Inventory, Shipping, Shopping Cart, Notification, Audit, Reporting | 30 days (Delete) | `order.events.v1.retry.*`, `order.events.v1.dlt` |
| `inventory.commands.v1` | `orderId` | Order Management | Inventory | 7 days (Delete) | `inventory.commands.v1.retry.*`, `inventory.commands.v1.dlt` |
| `inventory.events.v1` | `orderId` | Inventory | Order Management, Audit, Reporting | 30 days (Delete) | `inventory.events.v1.retry.*`, `inventory.events.v1.dlt` |
| `promotion.commands.v1` | `orderId` | Order Management | Promotion | 7 days (Delete) | `promotion.commands.v1.retry.*`, `promotion.commands.v1.dlt` |
| `promotion.events.v1` | `orderId` | Promotion | Order Management, Audit, Reporting | 30 days (Delete) | `promotion.events.v1.retry.*`, `promotion.events.v1.dlt` |
| `payment.commands.v1` | `orderId` | Order Management | Payment (`LatePaymentRefundRequested`, voids/refunds) | 30 days (Delete) | `payment.commands.v1.retry.*`, `payment.commands.v1.dlt` |
| `payment.events.v1` | `orderId` | Payment | Order Management, Notification, Audit, Reporting | 90 days (Delete) | `payment.events.v1.retry.*`, `payment.events.v1.dlt` |
| `shipping.events.v1` | `orderId` | Shipping | Order Management, Notification, Audit, Reporting | 30 days (Delete) | `shipping.events.v1.retry.*`, `shipping.events.v1.dlt` |
| `catalog.sync.v1` | `productId` | Product Catalog, Inventory (`InventoryAvailabilityChanged`), Promotion (`PromotionChanged`) | Product Catalog CQRS Indexer & Redis Invalidator | Compacted + 7d | `catalog.sync.v1.dlt` |
| `audit.security.v1` | `actorId` | User & Auth (WAL Buffer), API Gateway, All Services | Audit Service (WORM) | 90 days (+ S3 Object Lock Archive) | `audit.security.v1.dlt` |

### 2.3 Consumer Idempotency & Deduplication Contract

Every Kafka consumer MUST persist `(consumer_group, event_id)` in a unique-indexed `processed_events` table within the **same local database transaction** as the domain state update. Duplicate deliveries are safely acknowledged and skipped without re-executing side effects.
