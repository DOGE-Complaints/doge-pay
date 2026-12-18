# 05 — Security, privacy & settlement integrity (DOGEstonia Pay)

**Date (UTC):** `2026-12-18T13:14:18Z`  
**REQ doc:** Draft  
**Program Soft:** —  
**Profile:** `doge-pay` · focus `doge-pay`  
**Inbound source:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/05-security.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/05-security.md)  
**Related:** [`02-architecture.md`](02-architecture.md) · [`03-chain-adapters.md`](03-chain-adapters.md) · QA [`../delivery/qa.md`](../delivery/qa.md) · release [`../delivery/release.md`](../delivery/release.md) · reference [`../reference/INDEX.md`](../reference/INDEX.md) · roadmap [`../delivery/roadmap.md`](../delivery/roadmap.md) · remediation [`../analysis/2026-12-18-inbound-semantic-fidelity-remediation.md`](../analysis/2026-12-18-inbound-semantic-fidelity-remediation.md)  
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

## 2. Threat controls (AC)

| Threat | Control / release test |
|--------|------------------------|
| Forged client amount/recipient/network or paid callback | Server authoritative order and route snapshot; independent verification, authenticated state endpoints; mutation tests |
| Replayed tx / race | unique canonical evidence claim + transaction/locking, version checks, idempotent outbox per Woo order; concurrent worker tests |
| Wrong contract, fake token/approval | canonical verified asset identity, receipt success and Transfer event, exact recipient and amount |
| Wrong chain/reorg/fake provider | verified chain identity, canonical block inclusion, finality policy, recheck, optional provider corroboration; alert rather than silently fulfill |
| Shared-address ambiguity | unique address/reservation, explicit manual review; never guess payer from hash hint or amount alone |
| Guest IDOR/CSRF | order ownership or validated Woo order key in scoped server session, CSRF nonce/token checks, no secrets in URL/logs, test cross-order access |
| Admin privilege escalation | capability + nonce + server validation on every write/read; separated credentials access; audit config changes |
| SSRF from RPC URL | trusted admin-only config, allowlisted schemes/hosts/ports, block redirects or revalidate, DNS rebinding/IP checks, block cloud metadata and private destinations by default; explicit reviewed private-host allowlist for self-hosted services; no customer endpoint input |
| XSS/SQL injection | context escaping, prepared SQL, safe JSON, validate types/lengths and output; no remote code execution |
| Key leakage | never request wallet private keys or seed. Merchant public addresses only. Optional provider secrets stored server-side with protected config/env preferred; redact logs and diagnostics; no secrets to frontend. |
| DoS/spam | bounded cursor/pagination, rate limits per order/session/IP as appropriate, leases, retry backoff, timeout and queue caps, safe recovery |
| Supply chain | lockfile/SBOM, source reproducibility, scan PHP/JS dependencies, no opaque unreviewed payment app bundle or telemetry, checksummed release |
| Wallet deception | display chain + destination + amount before wallet prompt, no unlimited allowance, no seed/login trick, no auto-connect, reject unexpected chain change |
| Order race | reconcile order payable state and revision; multiple attempts cannot trigger multiple fulfillment; paid elsewhere → review |
| Privacy | minimum public chain data and order refs, no customer PII in blockchain memo, expose only own order, retention policy, redact diagnostic exports |

QA IDs Q01–Q25: [`../delivery/qa.md`](../delivery/qa.md).

---

## 3. Operational policies

TLS required for live site; hardened WP admin authentication; least-privilege DB and cron worker; routine backups restore evidence uniqueness and outbox state. Keep operational data as needed for merchant reconciliation and legal accounting; configurable retention, account for public blockchain immutability. No mandatory external reporting; opt-in diagnostics only if explicitly later approved. Provider processing disclosed with endpoint purpose, request contents, retention uncertainty; ensure applicable privacy/compliance review. No guarantee that use or issuance of a token complies with merchant jurisdiction; legal review before enabling individual routes, especially custom tokens/stablecoins.

---

## 4. Settlement checks (AC)

Store chain event separately from claim and Woo completion. Verify network, canonical block, successful transfer, asset identity, recipient, base-unit amount, attributable intent, finality and current order state; lock claim/state, enqueue outbox, commit. Outbox checks Woo transaction/order status and idempotency marker, uses `payment_complete` via Woo API once logically; retries reconcile crash between Woo side effect and outbox completion; test hooks/stock/email duplication.

**Exactly-once external side effects:** Do not promise exactly-once external side effects where Woo extension hooks aren't transactional. Monitor and escalate discrepancies.

Reorg pre-finality returns to waiting/review; after payment notify merchant and preserve evidence history. No automatic refund, replacement or reversal of fulfilled order. Provider errors fail closed for new confirmation, keep scanning and show unavailable state. Late evidence scan policy and retention documented with delivery gates. If order already paid by another method → Review.

---

## 5. Execution mapping

PAY-01 (license/reuse), PAY-12 (security/QA), supports PAY-13 release.
