# 02 — Architecture & data contracts (DOGEstonia Pay)

**Date (UTC):** `2026-12-18T13:14:18Z`  
**REQ doc:** Draft  
**Program Soft:** —  
**Profile:** `doge-pay` · focus `doge-pay`  
**Inbound source:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/02-architecture.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/02-architecture.md)  
**Related:** thin arch [`../architecture/00-overview.md`](../architecture/00-overview.md) · peers [`01-product.md`](01-product.md) · [`03-chain-adapters.md`](03-chain-adapters.md) · [`05-security.md`](05-security.md) · roadmap [`../delivery/roadmap.md`](../delivery/roadmap.md) · remediation [`../analysis/2026-12-18-inbound-semantic-fidelity-remediation.md`](../analysis/2026-12-18-inbound-semantic-fidelity-remediation.md)  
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

## 2. Proposed boundaries (names are derivable)

Woo Classic / Blocks / order-pay → authorized REST → payment intent + quote service → database.  
Admin → versioned route registry → intent service.  
Action Scheduler / CLI runner → chain adapters + pricing providers → RPC/indexer → independent verifier → evidence/claims → idempotent Woo completion outbox.  
Customer and admin read scoped server state; frontend never verifies settlement.

PHP 8.1 minimum candidate following upstream; actual WordPress/PHP/Woo supported versions pinned by tested matrix before publishing. Use Woo CRUD (HPOS) not posts/meta SQL for order writes. No node server required for plugin runtime. JS asset build reproducible; WP enqueue only checkout/order-pay and scoped admin. Use Action Scheduler durable jobs with cron/CLI fallback and health checks, bounded backoff/leases. No reliance on browser timers. Optional independently hosted indexer/RPC with clear adapter contract; route capability depends on it. WordPress database tables with prefix, migration version and transaction-capable engine.

---

## 3. Locked architectural decisions

| Area | Decision |
|------|----------|
| Authority | Server order total + route snapshot; client never settles |
| Runtime | WP plugin; no mandatory Node runtime |
| Jobs | Action Scheduler (+ cron/CLI fallback); no browser timers for settlement |
| Money math | Integer/atomic decimal strings; no JSON floating amounts |
| Order writes | Woo CRUD / HPOS — not ad-hoc posts SQL |
| PHP floor | 8.1 candidate — pin via tested matrix before publish |

---

## 4. Data model (AC — minimum persisted fields / constraints)

| Entity | Minimum persisted fields / constraints |
|--------|----------------------------------------|
| route_config | route ID, chain namespace/id, network environment, asset native/contract identifier, decimals, normalized receiving destination or watch-only allocator config, provider ID, finality policy, quote provider, enabled, version, timestamps, editor. Immutable versions once referenced. |
| intent | UUID, Woo order ID, order currency/total minor-unit string, order revision snapshot, route/version, quote ID, amount atomic decimal string, recipient, allocation/reservation ID, expiry UTC, lower scan bound, method, environment, state/reason, revision, created/updated. |
| quote | exact fiat amount/minor unit, rate numerator/denominator or decimal string, provider ID and observation time, rounding rule, amount atomic, expiry; reserve uniqueness adjustment separately if used, display exact payable amount. |
| evidence | canonical chain/environment, tx ID, output/log/event index, block height/hash, recipient, asset identifier, amount atomic, status, confirmation/finality observation, provider source, observed timestamps. Unique canonical event key, even across orders. |
| evidence_claim | unique event key → intent ID, allocation rule/version, timestamp, claim status. Atomic claim and state transition; no automatic reuse after reorg. |
| journal | monotonic ID, order/intent reference, event/reason, prior/new state, actor type/ID, sanitized metadata, correlation ID, timestamp. Append-only application semantics. |
| outbox | unique Woo order completion key, intent, state, retry count, next retry, last error, lease; reconciliation after crash. |
| scan_cursor | route and address scope, finalized & observed cursors, block hashes, lease, retry state. Paginated bounded scanning/reorg overlap. |

Use arbitrary precision integer strings for atomic units (PHP BCMath or audited equivalent); bounded precision and length; no JSON floating amounts. Index intents by order/state and expiry, evidence by route and recipient, job status/next run. Unique environment+chain+txid+event_index with chain-normalized ID. SQL prepared and schema migrations reversible/backup-aware; uninstall retains payment data unless explicit confirmed export/delete. No seeds, keys or sensitive payment credentials. Transaction-capable engine required for claim/state/outbox atomicity.

---

## 5. REST contract (proposed namespace `dogestonia-pay/v1`)

| Endpoint | Authorization | Semantics |
|----------|---------------|-----------|
| GET /orders/:id/routes | current WC owner/order-key scoped guest session | enabled healthy routes + method capability, no secrets |
| POST /orders/:id/intents | same + CSRF protections, idempotency key | validate payable order, create/resume immutable quote; permitted route/method |
| GET /intents/:id | owner-scoped | canonical public snapshot, progress and safe reason |
| POST /intents/:id/tx-hints | owner-scoped + rate limit | optional transaction reference as hint only; no state authority |
| POST /intents/:id/cancel | owner-scoped + CSRF | stop presenting quote; continue checking late evidence |
| GET/POST /admin/routes | appropriate capability + WP nonce | versioned settings and safe test result |
| POST /admin/routes/:id/test | admin + nonce | server-only endpoint diagnostics, throttled |
| GET /admin/journal | authorized manager | filtered, paginated sanitized events |
| POST /admin/intents/:id/reconcile | manager + nonce | rerun verification, no blind mark-paid; audited manual decisions |

Example intent (illustrative, not payable):

```json
{"id":"demo-intent","order_id":1042,"environment":"test","route_id":"usdc-ethereum","state":"awaiting_payment","amount_atomic":"49000000","decimals":6,"recipient":"DEMO_NOT_PAYABLE","expires_at":"2026-12-17T20:20:00Z","config_version":1,"methods":["wallet","direct"]}
```

Errors: stable machine codes + localized messages (`invalid_route`, `quote_expired`, `order_changed`, `provider_unavailable`, `not_authorized`, `conflict`). 401/403/404 avoid existence leaks, 409 for stale/order conflict, 429 rate limit, 503 provider outage. ETags/revisions optional; never trust price/recipient from client.

---

## 6. State machine (AC)

Quoted → Awaiting → Detected → Confirming → Confirmed → Paid.  
Awaiting → Expired or Cancelled; both → Review on late evidence.  
Detected/Confirming → Review on ambiguity, reorg, discrepancy. Review → Confirming only after validated resolution. Paid → Review flag on post-finality reorg (do not automatically reverse Woo fulfillment).

Provider outage is a health overlay, never proof of failure. Underpayment may remain pending while safely attributable additional transfers are possible; otherwise review. Overpayment requires merchant review, not automatic refund. State and chain observations separated; confirmed not necessarily Woo paid until outbox succeeds. If Woo already paid by another method route to review. Never automatically unfulfill a shipped order after reorg; raise critical alert. Reconcile all open and recently expired/cancelled intents within documented retention/scan policy. Recheck order total/stock/status before completion; changed/cancelled order routes to review.

---

## 7. Execution mapping

PAY-02 (skeleton/schema/worker), supports PAY-03…13.
