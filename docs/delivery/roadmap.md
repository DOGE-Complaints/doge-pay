# Implementation roadmap — doge-pay (project SSOT)

**Updated:** `2026-12-18T11:58:18Z`  
**Traces inbound (unchanged):** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/roadmap.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/roadmap.md)  
**Coverage owners:** [../analysis/2026-12-18-kit-coverage-matrix.md](../analysis/2026-12-18-kit-coverage-matrix.md)

Priority P0 = blocks money-safe release; P1 = usability/ops; P2 = deferred optional. All PAY tasks are **planned** — plugin code **Absent**.

| Task | Priority | Depends | Owner | Status |
|------|----------|---------|-------|--------|
| PAY-01 | P0 | — | REQ-05 + reference | Todo · planned |
| PAY-02 | P0 | 01 | REQ-02 | Todo · planned |
| PAY-03 | P0 | 02 | REQ-01 · REQ-02 | Todo · planned |
| PAY-04 | P0 | 02 | REQ-03 · REQ-04 | Todo · planned |
| PAY-05 | P0 | 03,04 | REQ-03 | Todo · planned |
| PAY-06 | P0 | 05 | REQ-03 | Todo · planned |
| PAY-07 | P0 | 05 | REQ-03 | Todo · planned |
| PAY-08 | P0 | 05 | REQ-03 | Todo · planned |
| PAY-09 | P0 gate / deferred | 04,06 | REQ-01 · REQ-03 | Todo · LOVE disabled |
| PAY-10 | P1 | 03–08 | REQ-01 · ux | Todo · planned |
| PAY-11 | P1 | 04–08 | REQ-04 | Todo · planned |
| PAY-12 | P0 | 02–11 | REQ-05 · qa | Todo · planned |
| PAY-13 | P0 | 12 | release | Todo · planned |

## Milestones (from kit)

| M | Meaning | Status |
|---|---------|--------|
| M0 | license/reuse + architecture ADR | Todo |
| M1 | Ethereum USDC vertical slice test env | Todo |
| M2 | USDT ETH/TRON + DOGE + worker resilience | Todo |
| M3 | UX/admin + LOVE disabled | Todo |
| M4 | QA/security/release | Todo |
| LOVE activation | separate; author evidence | BLOCKED |

Generic WP shortcode / Amanita integration = P2, separate scope.
