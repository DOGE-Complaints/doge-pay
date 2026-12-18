# Implementation roadmap — doge-pay (project SSOT)

**Updated:** `2026-12-18T13:14:18Z`  
**Traces inbound:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/roadmap.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/roadmap.md)  
**Coverage owners:** [../analysis/2026-12-18-kit-coverage-matrix.md](../analysis/2026-12-18-kit-coverage-matrix.md)

Priority P0 = blocks money-safe release; P1 = usability/ops; P2 = deferred optional. All PAY tasks are **planned** — plugin code **Absent**.

| Task | Priority | Depends | Owner | Deliverable / exit gate | Status |
|------|----------|---------|-------|-------------------------|--------|
| PAY-01 | P0 | — | REQ-05 + reference | Verify source and license, file-level reuse ledger, dependency threat review, source build plan | Todo · planned |
| PAY-02 | P0 | 01 | REQ-02 | WP plugin skeleton, schema migrations, intent/event/outbox/worker; no unsolicited network calls | Todo · planned |
| PAY-03 | P0 | 02 | REQ-01 · REQ-02 | Woo classic, Blocks, HPOS, order-pay and guest auth; order total authoritative | Todo · planned |
| PAY-04 | P0 | 02 | REQ-03 · REQ-04 | Versioned route/capability registry, merchant config validation, disabled custom drafts | Todo · planned |
| PAY-05 | P0 | 03,04 | REQ-03 | Integer quotes, rate provider, expiry, atomic reservations, order change handling | Todo · planned |
| PAY-06 | P0 | 05 | REQ-03 | Ethereum USDC/USDT direct and wallet, event scanning, finality, regression fixtures | Todo · planned |
| PAY-07 | P0 | 05 | REQ-03 | TRON USDT adapter, indexed verification, canonical addresses, wallet/direct capability | Todo · planned |
| PAY-08 | P0 | 05 | REQ-03 | Native DOGE UTXO adapter, direct instruction, watch-only or reservation, tested detection | Todo · planned |
| PAY-09 | P0 gate / deferred | 04,06 | REQ-01 · REQ-03 | DogeOS adapter boundary, LOVE draft and disabled live route; testnet only after verified facts; activate separately after author gate | Todo · LOVE disabled |
| PAY-10 | P1 | 03–08 | REQ-01 · ux | Distinct customer UX, exact brand, selection, two methods, statuses, mobile/dark/accessibility | Todo · planned |
| PAY-11 | P1 | 04–08 | REQ-04 | merchant setup, addresses, providers, custom draft, journal, diagnostics | Todo · planned |
| PAY-12 | P0 | 02–11 | REQ-05 · qa | independent security/QA, crash/reorg/negative tests, privacy and ops sign-off | Todo · planned |
| PAY-13 | P0 | 12 | release | reproducible GPL-compatible source+install ZIP, docs, SBOM, checksums, release gates | Todo · planned |

## Milestones (from kit)

| M | Meaning | Status |
|---|---------|--------|
| M0 | license/reuse decision, architecture ADR | Todo |
| M1 | vertical slice Ethereum USDC test environment, one Woo order → payment evidence → order receipt | Todo |
| M2 | USDT Ethereum/TRON, DOGE and worker resilience | Todo |
| M3 | all UX/admin and disabled LOVE | Todo |
| M4 | QA/security/release | Todo |
| LOVE activation | separate milestone blocked on author/network evidence; not on v1 critical path | BLOCKED |

No speculative estimates; size after slice M1. Generic WP shortcode and Amanita integration P2, separate scope.
