# Proposal — doge-pay backlog stories (await OP approve)

**UTC:** `2026-12-18T11:58:18Z`  
**Guide:** [`docs/methodology/Zeya888-builder-queue/guides/high-invent-risk-story-intake.md`](../../../docs/methodology/Zeya888-builder-queue/guides/high-invent-risk-story-intake.md)  
**Status:** **AWAITING OP APPROVE** — do **not** materialize `STORY-DOGEPAY-*` until approve + «запиши».  
**Trigger:** crypto settlement / custody / chain matching = high invent-risk.

## Proposed epic

| Key | Title |
|-----|-------|
| EPIC-DOGEPAY-01-payment-core | Non-custodial Woo payment core (PAY-01…13) |

## Proposed stories (one-line scopes)

| Key | Scope | Depends | Owner REQ / PAY |
|-----|-------|---------|-----------------|
| STORY-DOGEPAY-01-license-reuse-ledger | Verify ZIP hash, license, file-level reuse ledger, dependency threat | — | REQ-05 · PAY-01 |
| STORY-DOGEPAY-02-plugin-skeleton-schema | WP plugin skeleton, migrations, intent/event/outbox/worker; no unsolicited network | 01 | REQ-02 · PAY-02 |
| STORY-DOGEPAY-03-woo-checkout-seams | Classic/Blocks/HPOS/order-pay/guest; order total authoritative | 02 | REQ-01 · PAY-03 |
| STORY-DOGEPAY-04-route-registry | Versioned registry + merchant validation; LOVE disabled draft | 02 | REQ-03/04 · PAY-04 |
| STORY-DOGEPAY-05-quotes-reservations | Integer quotes, expiry, atomic reservations, order change | 03,04 | REQ-03 · PAY-05 |
| STORY-DOGEPAY-06-evm-usdc-usdt | Ethereum adapters + fixtures | 05 | REQ-03 · PAY-06 |
| STORY-DOGEPAY-07-tron-usdt | TRON USDT adapter | 05 | REQ-03 · PAY-07 |
| STORY-DOGEPAY-08-doge-utxo | Native DOGE adapter | 05 | REQ-03 · PAY-08 |
| STORY-DOGEPAY-09-love-boundary | DogeOS LOVE boundary; live disabled | 04,06 | REQ-01/03 · PAY-09 |
| STORY-DOGEPAY-10-customer-ux | Checkout UX per artboards/states | 03–08 | REQ-01 · PAY-10 |
| STORY-DOGEPAY-11-merchant-admin | Setup/journal/diagnostics | 04–08 | REQ-04 · PAY-11 |
| STORY-DOGEPAY-12-security-qa | Independent security/QA matrix Q01–24 | 02–11 | REQ-05 · PAY-12 |
| STORY-DOGEPAY-13-release-packaging | Reproducible ZIP/docs/SBOM/release gates | 12 | delivery · PAY-13 |

## Coverage matrix (invent-risk / AC samples)

| Id | From | Covered by proposed story | Notes |
|----|------|---------------------------|-------|
| P-01 | REQ-01 | 02, 03 | install/activate |
| P-02 | REQ-01 | 04, 06–08 | routes |
| P-03 | REQ-01 | 09 | LOVE gate |
| P-06 | REQ-01 | 05 | quotes |
| P-07–P-08 | REQ-01 | 06–08, 12 | evidence + settle |
| P-10 | REQ-01 | 10 | UX |
| P-11–P-13 | REQ-01 | 01, 12, 13 | privacy/OSS/release |
| A-REST | REQ-02 | 02, 03 | REST Absent until 02 |
| A-STATE | REQ-02 | 05–08, 12 | state machine |
| C-EVM | REQ-03 | 06 | Transfer logs |
| C-TRON | REQ-03 | 07 | |
| C-DOGE | REQ-03 | 08 | UTXO |
| C-MATCH | REQ-03 | 05, 12 | reservation/review |
| M-ONBOARD | REQ-04 | 11 | |
| S-CLAIM | REQ-05 | 12 | unique claim |
| S-SSRF | REQ-05 | 12 | RPC URL |
| S-SUPPLY | REQ-05 | 01, 13 | reuse/SBOM |

**Residual:** Full Q01–Q25 rows owned by story 12 + qa.md; detailed task split deferred to P1.3 after approve.

## OP decision needed

Approve / amend story keys → then materialize under `docs/tasks/backlog-stories/` via «запиши» / P1.3.
