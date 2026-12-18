# 05 — Security, privacy & settlement integrity (DOGEstonia Pay)

**Date (UTC):** `2026-12-18T11:58:18Z`  
**REQ doc:** Draft  
**Program Soft:** —  
**Profile:** `doge-pay` · focus `doge-pay`  
**Inbound source:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/05-security.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/05-security.md)  
**Related:** [`02-architecture.md`](02-architecture.md) · [`03-chain-adapters.md`](03-chain-adapters.md) · QA [`../delivery/qa.md`](../delivery/qa.md) · release [`../delivery/release.md`](../delivery/release.md) · reference [`../reference/INDEX.md`](../reference/INDEX.md) · roadmap [`../delivery/roadmap.md`](../delivery/roadmap.md)  
**Scope lock:** Threat model, ops policies, settlement checks. Product FR → REQ-01.  
**name ≠ create:** Tests/SBOM Absent until implement/QA waves.

---

## 0. Verified as-is

| Seam | Fact |
|------|------|
| Security test suite | **Absent** |
| SBOM / lockfile | **Absent** |
| Upstream reuse ledger | **Not started** (PAY-01) — zip Present in inbound only |

---

## 1. Purpose

Fail-closed settlement: forged client amounts cannot pay; claims unique; reorg/provider abuse handled; no key leakage; privacy minimum; release blocked on unresolved high severity.

---

## 2. Threat controls (AC — summary)

| Threat | Control |
|--------|---------|
| Forged client amount/recipient/paid callback | Server snapshot + independent verify |
| Replay / race | unique evidence claim + idempotent outbox |
| Wrong token / chain / reorg | canonical asset+chain+finality; alert not silent fulfill |
| Shared-address ambiguity | reservation or review; never guess from hint alone |
| Guest IDOR / CSRF | order ownership/key + nonces; no secrets in URL/logs |
| Admin escalation | capability + nonce + validation; audit config |
| SSRF from RPC URL | admin-only; scheme/host allowlist; block metadata/private by default |
| XSS/SQLi | escaping; prepared SQL; typed lengths |
| Key leakage | no seeds; secrets server-side; redact |
| DoS | bounds, rate limits, leases, backoff |
| Supply chain | lockfile/SBOM; no opaque unreviewed payment bundle |
| Wallet deception | show chain+dest+amount; no unlimited allowance |
| Order race | revision reconcile; one fulfillment |
| Privacy | min PII; own-order only; retention policy |

Full table: inbound `05-security.md`. QA IDs Q01–Q25: [`../delivery/qa.md`](../delivery/qa.md).

---

## 3. Settlement checks (AC)

Store evidence ≠ claim ≠ Woo completion. Verify network/block/transfer/asset/recipient/amount/intent/finality/order state; lock claim; enqueue outbox; Woo `payment_complete` once; crash reconcile. Pre-finality reorg → pending/review; post-paid reorg → alert, preserve fulfillment. No automatic refund/reversal of fulfilled order.

---

## 4. Execution mapping

PAY-01 (license/reuse), PAY-12 (security/QA), supports PAY-13 release.
