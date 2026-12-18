# 02 — Architecture & data contracts (DOGEstonia Pay)

**Date (UTC):** `2026-12-18T11:58:18Z`  
**REQ doc:** Draft  
**Program Soft:** —  
**Profile:** `doge-pay` · focus `doge-pay`  
**Inbound source:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/02-architecture.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/02-architecture.md)  
**Related:** thin arch [`../architecture/00-overview.md`](../architecture/00-overview.md) · peers [`01-product.md`](01-product.md) · [`03-chain-adapters.md`](03-chain-adapters.md) · [`05-security.md`](05-security.md) · roadmap [`../delivery/roadmap.md`](../delivery/roadmap.md)  
**Scope lock:** Boundaries, data model, REST contract, state machine. Adapter internals → REQ-03.  
**name ≠ create:** Entity/REST names are proposed; do not create tables/routes until implement wave.

---

## 0. Verified as-is

| Seam | Fact |
|------|------|
| DB tables / migrations | **Absent** |
| REST `dogestonia-pay/v1` | **Absent** |
| Action Scheduler jobs | **Absent** |

---

## 1. Purpose

Define server-authoritative payment core boundaries so Woo checkout never verifies settlement, and evidence→claim→outbox remains crash-safe and idempotent.

---

## 2. Locked architectural decisions

| Area | Decision |
|------|----------|
| Authority | Server order total + route snapshot; client never settles |
| Runtime | WP plugin; no mandatory Node runtime |
| Jobs | Action Scheduler (+ cron/CLI fallback); no browser timers for settlement |
| Money math | Integer/atomic decimal strings; no JSON floats |
| Order writes | Woo CRUD / HPOS — not ad-hoc posts SQL |
| PHP floor | 8.1 candidate — pin via tested matrix before publish |

---

## 3. Data model (AC — minimum persisted)

| Entity | Constraints (summary) |
|--------|------------------------|
| route_config | versioned; immutable once referenced; enabled + provider + finality + quote |
| intent | UUID; Woo order; quote; amount atomic; recipient; expiry; state/reason |
| quote | fiat minor units; rate; provider observation; expiry; payable atomic |
| evidence | canonical chain event key; amount; finality observation |
| evidence_claim | unique event → intent; atomic; no auto-reuse after reorg |
| journal | append-only sanitized events |
| outbox | unique Woo completion key; retries/leases |
| scan_cursor | route/address scope; finalized/observed; reorg overlap |

Full field lists: inbound `02-architecture.md`.

---

## 4. REST contract (proposed namespace `dogestonia-pay/v1`)

| Endpoint | Auth | Semantics |
|----------|------|-----------|
| GET /orders/:id/routes | order owner / order-key guest | enabled healthy routes; no secrets |
| POST /orders/:id/intents | same + CSRF + idempotency | create/resume quote |
| GET /intents/:id | owner-scoped | public snapshot |
| POST /intents/:id/tx-hints | owner + rate limit | hint only; not authority |
| POST /intents/:id/cancel | owner + CSRF | stop presenting; keep late scan |
| GET/POST /admin/routes | capability + nonce | versioned settings |
| POST /admin/routes/:id/test | admin + nonce | throttled diagnostics |
| GET /admin/journal | manager | paginated sanitized |
| POST /admin/intents/:id/reconcile | manager + nonce | reverify; no blind mark-paid |

Errors: stable machine codes; 401/403/404 avoid leaks; 409 conflict; 429; 503 provider.

---

## 5. State machine (AC)

Quoted → Awaiting → Detected → Confirming → Confirmed → Paid.  
Awaiting → Expired/Cancelled; late evidence → Review.  
Paid → Review flag on post-finality reorg (do not auto-unfulfill).  
Provider outage = health overlay, not proof of failure.

---

## 6. Execution mapping

PAY-02 (skeleton/schema/worker), supports PAY-03…13.
