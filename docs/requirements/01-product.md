# 01 — Product & functional (DOGEstonia Pay)

**Date (UTC):** `2026-12-18T13:14:18Z`  
**REQ doc:** Draft  
**Program Soft:** — (no Soft program until stories Accepted)  
**Profile:** `doge-pay` · focus `doge-pay`  
**Inbound source:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/01-product.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/01-product.md)  
**Related:** peer [`02-architecture.md`](02-architecture.md) · [`03-chain-adapters.md`](03-chain-adapters.md) · [`04-merchant.md`](04-merchant.md) · [`05-security.md`](05-security.md) · UX [`../ux/INDEX.md`](../ux/INDEX.md) · roadmap [`../delivery/roadmap.md`](../delivery/roadmap.md) · coverage [`../analysis/2026-12-18-kit-coverage-matrix.md`](../analysis/2026-12-18-kit-coverage-matrix.md) · DECISIONS [`../DECISIONS.md`](../DECISIONS.md) · remediation [`../analysis/2026-12-18-inbound-semantic-fidelity-remediation.md`](../analysis/2026-12-18-inbound-semantic-fidelity-remediation.md)  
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

## 1. Purpose / Vision

A small business can accept direct blockchain payment without creating an account with a payment processor. DOGEstonia Pay supplies trustworthy order settlement, not a wallet or exchange. Universally usable branding, free/open source, easy default settings, self-hosted control. The merchant remains responsible for addresses, refunds, accounting and local compliance.

Standalone open-source non-custodial WordPress/WooCommerce payment gateway: buyer pays merchant-controlled address; DOGEstonia does not collect funds, require accounts, add surcharge, or route through proprietary custody. Scope = Woo order settlement with reusable internal payment core. Generic WP buttons / Amanita = separate later features.

---

## 2. Actors and scope

**Actors:** Customer (guest or logged in), Woo shop manager (payment operations), administrator (configuration and secrets), background verifier, blockchain/RPC or indexer, optional quote provider.

**In scope V1:** WooCommerce classic checkout + Blocks + order-pay, HPOS; WordPress plugin bootstraps safely with Woo absent. Reusable internal core (no mandatory separate SaaS).

**Scope exclusions (explicit):** No bridges, swaps, staking, token issuance, private key management, custodial refunds, fiat payouts or new contracts. Future Amanita integration via explicit service/events, optional not a dependency.

---

## 3. Locked product decisions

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

## 4. Functional requirements (AC)

| ID | Requirement | Priority |
|----|-------------|----------|
| P-01 | Install/activate via WP, activate gateway in Woo, onboard and enable individual routes. No external account required by DOGEstonia. Optional third-party RPC/quote provider accounts disclosed. Woo absent safe bootstrap. | P0 |
| P-02 | Asset plus network selected together. USDC / Ethereum ERC-20; USDT / Ethereum ERC-20; USDT / TRON TRC-20; DOGE / Dogecoin L1. Each route independently enabled and operationally healthy. | P0 |
| P-03 | LOVE / DogeOS custom token (author tokenomics), feature gated. Neither DOGE nor presumed stablecoin; no assumed contract/peg. UI preview in design or explicit demo only. | P0 gate |
| P-04 | Wallet and direct transfer where supported by selected route. Show exact destination, amount, fee context, network, expiry. No wallet requirement for direct transfer. | P0 |
| P-05 | Merchant receiving addresses and network configuration via settings; no private key. Route disabled until validated, test succeeds and merchant explicitly enables. | P0 |
| P-06 | Server quotes Woo order amount/currency, immutable recipient/asset/network/config version and expiry. Display separately from fees; no hidden markup. Network fee context distinct from payment amount. | P0 |
| P-07 | Detect, validate and reconcile independently even with browser closed; handle duplicate, partial, excess, late, wrong network/asset, reorg and provider outage. Full background processing and recovery policy. | P0 |
| P-08 | Set Woo paid only after confirmation and atomic evidence assignment. Idempotent stock/email/order transitions; preserve Woo fulfillment semantics. | P0 |
| P-09 | Admin journal, diagnostics, configuration history, pending and exception views, evidence links and recovery actions. Operation detail sufficient for reconciliation. | P1 |
| P-10 | Accessible mobile/desktop light/dark checkout, original logo throughout, mascot in confirmation/success, subtle golden DOGE family, no preselection. Localization-ready, English initial locale. Concrete responsive, dark, branding and accessibility requirements in UX canon. | P1 |
| P-11 | No mandatory telemetry, no default outbound call unrelated to active payment, no central fee, no custody. Disclose optional integrations and data sent to providers. | P0 |
| P-12 | Auditable open source, upstream attribution and source distribution, documented self-hosting, reproducible build, dependency audit. Source-distribution obligations explicit. | P0 |
| P-13 | Safe defaults, merchant operational checklist, sandbox/live isolation, complete negative tests and documented residual risk. | P0 |

---

## 5. Happy path (acceptance narrative)

Customer chooses crypto in Woo, places order (pending), selects an enabled route and method, obtains server quote, transfers using wallet or copied address/amount/QR, sees independent detection then confirmation, and returns to Woo receipt. An interrupted customer can recover existing order through authenticated order-pay/order key. Merchant can inspect intent/event trail and see why payment did or did not settle. An order may have multiple attempts but only one fulfillment. Guest authorization must not disclose other merchant orders. Zero totals use Woo's native free order path.

---

## 6. Execution mapping

PAY-03, PAY-10 (and product slices of PAY-02/04/09) — see [../delivery/roadmap.md](../delivery/roadmap.md).
