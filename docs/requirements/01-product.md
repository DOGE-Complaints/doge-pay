# 01 — Product & functional (DOGEstonia Pay)

**Date (UTC):** `2026-12-18T11:58:18Z`  
**REQ doc:** Draft  
**Program Soft:** — (no Soft program until stories Accepted)  
**Profile:** `doge-pay` · focus `doge-pay`  
**Inbound source:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/01-product.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/01-product.md)  
**Related:** peer [`02-architecture.md`](02-architecture.md) · [`03-chain-adapters.md`](03-chain-adapters.md) · [`04-merchant.md`](04-merchant.md) · [`05-security.md`](05-security.md) · UX [`../ux/INDEX.md`](../ux/INDEX.md) · roadmap [`../delivery/roadmap.md`](../delivery/roadmap.md) · coverage [`../analysis/2026-12-18-kit-coverage-matrix.md`](../analysis/2026-12-18-kit-coverage-matrix.md) · DECISIONS [`../DECISIONS.md`](../DECISIONS.md)  
**Scope lock:** Product vision, actors, FR P-01…P-13, happy path. Architecture entities → REQ-02. Adapters → REQ-03. Merchant UI → REQ-04. Threats → REQ-05.  
**name ≠ create:** Paths and plugin modules named here are acceptance targets. Do not scaffold PHP until OP implement wave.

---

## 0. Verified as-is

| Seam | Fact |
|------|------|
| `doge-pay/` plugin code | **Absent** (empty nested repo beyond docs) |
| WooCommerce gateway | **Absent** |
| Live routes / LOVE | **Absent** / LOVE must stay disabled until author facts |

---

## 1. Purpose

Standalone open-source non-custodial WordPress/WooCommerce payment gateway: buyer pays merchant-controlled address; DOGEstonia does not collect funds, require accounts, add surcharge, or route through proprietary custody. Scope = Woo order settlement with reusable internal payment core. Generic WP buttons / Amanita = separate later features.

---

## 2. Locked product decisions

| Area | Decision |
|------|----------|
| Custody | Merchant-owned destinations only; no keys/seeds in plugin |
| Accounts | No mandatory DOGEstonia account |
| Fees | No plugin surcharge; network/provider fees not eliminated |
| Routes (v1) | USDC/Ethereum; USDT/Ethereum; USDT/TRON; DOGE/Dogecoin L1 — independently enabled |
| LOVE / DogeOS | Author custom token; feature-gated; not a presumed stablecoin; no invent contract/peg |
| Settlement authority | Server-side only; never mark paid from client receipt/signature |
| Brand | Original logo/mascot; soft gold; no route preselection |

---

## 3. Functional requirements (AC)

| ID | Requirement | Priority |
|----|-------------|----------|
| P-01 | Install/activate via WP; enable gateway in Woo; onboard routes; no DOGEstonia external account | P0 |
| P-02 | Asset+network together; four canonical routes independently enabled when healthy | P0 |
| P-03 | LOVE gated; UI preview/demo only until activation gate | P0 gate |
| P-04 | Wallet and/or direct transfer per route capability; exact destination/amount/fee/network/expiry | P0 |
| P-05 | Merchant addresses via settings; no private key; route disabled until validated+enabled | P0 |
| P-06 | Server quotes from Woo total; immutable recipient/asset/network/config/expiry; no hidden markup | P0 |
| P-07 | Independent detect/reconcile; duplicate/partial/excess/late/wrong/reorg/outage handled | P0 |
| P-08 | Woo paid only after confirmation + atomic evidence; idempotent fulfillment | P0 |
| P-09 | Admin journal, diagnostics, pending/exception, evidence, recovery | P1 |
| P-10 | Accessible checkout; brand rules; EN locale initial; localization-ready | P1 |
| P-11 | No mandatory telemetry; no unsolicited outbound; disclose optional integrations | P0 |
| P-12 | Auditable OSS, attribution, reproducible build, dependency audit | P0 |
| P-13 | Safe defaults, checklist, sandbox/live isolation, negative tests, residual risk docs | P0 |

---

## 4. Happy path (acceptance narrative)

Customer selects crypto → pending order → enabled route/method → server quote → wallet or direct transfer → independent detection/confirmation → Woo receipt. Recover via order-pay/order key. One fulfillment per order despite multiple attempts. Guest auth must not leak other orders. Zero totals use Woo free-order path.

---

## 5. Execution mapping

PAY-03, PAY-10 (and product slices of PAY-02/04/09) — see [../delivery/roadmap.md](../delivery/roadmap.md).
