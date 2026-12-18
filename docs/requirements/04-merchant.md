# 04 — Merchant configuration & operations (DOGEstonia Pay)

**Date (UTC):** `2026-12-18T13:14:18Z`  
**REQ doc:** Draft  
**Program Soft:** —  
**Profile:** `doge-pay` · focus `doge-pay`  
**Inbound source:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/04-merchant.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/04-merchant.md)  
**Related:** [`01-product.md`](01-product.md) · [`03-chain-adapters.md`](03-chain-adapters.md) · UX merchant [`../ux/INDEX.md`](../ux/INDEX.md) · [`../ux/merchant-states.md`](../ux/merchant-states.md) · roadmap [`../delivery/roadmap.md`](../delivery/roadmap.md) · remediation [`../analysis/2026-12-18-inbound-semantic-fidelity-remediation.md`](../analysis/2026-12-18-inbound-semantic-fidelity-remediation.md)  
**Scope lock:** Admin navigation, onboarding, route fields, journal, diagnostics. Customer checkout UX → REQ-01 P-10 + ux canon.  
**name ≠ create:** Admin pages Absent until implement wave.

---

## 0. Verified as-is

| Seam | Fact |
|------|------|
| WP admin pages | **Absent** |
| Payment journal | **Absent** |

---

## 1. Purpose

Safe merchant onboarding and operations without private keys: validate destinations/providers, enable routes explicitly, operate journal/diagnostics with capability separation.

---

## 2. Locked decisions

| Area | Decision |
|------|----------|
| Secrets | Never ask seed/private key |
| Enable | Disabled until network+destination+provider+quote checks pass; explicit enable |
| Environments | Sandbox/live separated; prominent banner |
| Address change | Never mutates existing intents; keep monitoring old destination |
| Disable route | Stops new quotes; outstanding intents still monitored |
| Delete route | Soft-deactivates; records retained |
| LOVE | Preconfigured disabled draft; no invented contract/rate |
| Refunds | Merchant wallet separately; no automated signing |
| Manual Woo status | External status recorded; never labeled on-chain verified |

---

## 3. Navigation

WooCommerce > Settings > Payments > DOGEstonia Pay (enable gateway, manage link). DOGEstonia Pay subpages: Setup / Routes & addresses / Custom assets / Providers & safety / Payments / Diagnostics. Admin UI uses WP permissions/styles and original logo; mascot only setup completion/positive health. No private-key or seed input. WP settings fields server allowlisted, sanitized, nonces/capability checked. Separate manage config vs payment operations; use `manage_options` or dedicated capability for secrets/settings, `manage_woocommerce` or narrower dedicated capability for journal.

---

## 4. Guided onboarding

1. Welcome: shop currency/order lifecycle, non-custodial explanation, network fees independent; choose test mode first (isolated fixtures or testnet). Next.
2. Select routes: every asset and network explicit. Enter public destination or validated watch-only allocator only for Dogecoin; network-specific checksum validation. Per-route destination even when ETH addresses same; never silently copy Ethereum recipient into TRON. Confirm address control and network support; optional proof-of-control only if an independently reviewed safe mechanism exists, not required. Never ask for secrets.
3. Providers: suggested vetted provider or custom server-only endpoint, credentials optional, test chain identity, latest blocks, indexed history required, quote availability, scheduler. Document data shared. Do not silently use external vendor telemetry. RPC health and scan coverage must pass before enable. Indexing coverage check before activation; cannot bypass safe minimum finality.
4. Review route list and checkout preview, confirm receiving destination and exact test/live distinction. Test transaction in sandbox; activate production only on explicit final review after checklist. No route auto-enabled or auto-selected. Detect settings version conflict; reload latest before retry.

---

## 5. Route fields and rules (AC)

| Field | Admin behavior |
|-------|----------------|
| Enable | toggle disabled until verified network, destination, provider and quote |
| Asset/network | registry label, chain ID/namespace; canonical token/decimals read-only for standard assets |
| Destination | public address, validation status, copy, confirm changes; version snapshot |
| Allocation | fixed address + safe reservation or optional DOGE watch-only; explanation |
| Methods | auto-derived from tested capabilities; merchant can disable supported method |
| Confirmation | conservative reviewed default; advanced change audit; cannot bypass safe minimum |
| Price policy | source, max age, expiry, merchant fixed rate if explicitly supported; no implicit peg |
| Provider | endpoint/reference, last test, index capability; secret masked, write-only |
| Test / Save | Test independent of Save; save atomic/config version; errors inline; enable separate |
| Environment | sandbox/live separated; prominent banner; no migration of test evidence |

Address editing never changes existing intents; display old destination in journal and keep monitoring through expiry+late policy. Disable route stops new quotes but outstanding intents still monitored. Delete route soft-deactivates while records retained. Confirm enable, environment switch, address changes, provider/finality changes; audit actor and timestamp. Never echo secrets after save. Custom assets screen supports draft definition (symbol, chain, verified contract, decimals, rate, provider, finality, activation checklist); LOVE preconfigured as disabled draft with no invented contract and no default rate. New custom asset can't inherit another token identity. Preserve history of addresses, configurations and payment events.

---

## 6. Payment journal (AC)

Filter date/status/route/order/transaction; columns, order link, route, quoted/observed amount, confirmation status, last check, reason. Detail: immutable quote, public receiving address available to authorized staff, event list, independent evidence source/explorer and Woo order status. Retry verification, record note, escalate ambiguous transfers, attach evidence and reverify; no one-click unverified paid action. If merchant chooses Woo's independent manual order workflow, journal records external status and never labels it on-chain verified — these are two different facts. Refund guidance: merchant initiates separately from own wallet; link evidence, no automated signing, avoid blindly refunding originating exchange address. CSV export authorized, escape formula prefixes, no secrets, include UTC timestamps; retention/erase documented and accounting obligations considered.

---

## 7. Diagnostics (AC)

Last successful poll, latest chain height, cursor lag, provider quota/errors, event discovery capability, scheduler last/next job, pending counts and oldest age, price freshness, PHP/WP/Woo versions, test/live, config health, safe export redacting tokens/URLs with credentials. Alert merchant for disabled provider, stuck jobs, stale quotes, reorg and review queue. Never claim payment failure solely from RPC outage. Help links to self-hosting and manual reconciliation.

---

## 8. Execution mapping

PAY-11 (primary); supports PAY-04.
