# 04 — Merchant configuration & operations (DOGEstonia Pay)

**Date (UTC):** `2026-12-18T11:58:18Z`  
**REQ doc:** Draft  
**Program Soft:** —  
**Profile:** `doge-pay` · focus `doge-pay`  
**Inbound source:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/04-merchant.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/04-merchant.md)  
**Related:** [`01-product.md`](01-product.md) · [`03-chain-adapters.md`](03-chain-adapters.md) · UX merchant [`../ux/INDEX.md`](../ux/INDEX.md) · roadmap [`../delivery/roadmap.md`](../delivery/roadmap.md)  
**Scope lock:** Admin navigation, onboarding, route fields, journal, diagnostics. Customer checkout UX → REQ-01 P-10 + ux INDEX.  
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
| LOVE | Preconfigured disabled draft; no invented contract/rate |
| Refunds | Merchant wallet separately; no automated signing |

---

## 3. Navigation & onboarding (AC)

WooCommerce → Settings → Payments → DOGEstonia Pay; subpages Setup / Routes / Custom assets / Providers / Payments / Diagnostics.  
Guided steps: welcome (test mode first) → routes/addresses → providers/tests → review → sandbox test → explicit production enable. No auto-enable/auto-select.

---

## 4. Route fields (AC)

Enable; asset/network (canonical read-only for standards); destination validation; allocation mode; methods; confirmation policy; price policy; provider; Test vs Save distinct; environment. Confirm dangerous changes; audit actor/time; never echo secrets after save.

---

## 5. Journal & diagnostics (AC)

Filters; order/route/amounts/status/evidence/explorer; retry verify; notes; escalate; no one-click unverified paid. CSV export authorized, formula-escape, no secrets. Diagnostics: poll health, cursor lag, scheduler, pending ages, versions, redacted export. Alerts for stuck jobs/stale quotes/reorg/review queue — not “payment failed” from RPC alone.

---

## 6. Execution mapping

PAY-11 (primary); supports PAY-04.
