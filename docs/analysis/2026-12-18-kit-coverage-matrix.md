# Kit → project coverage matrix

**UTC:** `2026-12-18T11:58:18Z`  
**Inbound:** `docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/`  
**Locks:** [context-lock](./2026-12-18-inbound-kit-process-context-lock.md) U3/U4

## Kit files → project targets

| Kit path | Project target | Status |
|----------|----------------|--------|
| README.md / AGENTS.md | `docs/PROVENANCE.md` + `docs/README.md` | named |
| requirements/01-product.md | `docs/requirements/01-product.md` | named |
| requirements/02-architecture.md | `docs/requirements/02-architecture.md` + thin `docs/architecture/00-overview.md` | named |
| requirements/03-chain-adapters.md | `docs/requirements/03-chain-adapters.md` | named |
| requirements/04-merchant.md | `docs/requirements/04-merchant.md` | named |
| requirements/05-security.md | `docs/requirements/05-security.md` | named |
| delivery/roadmap.md | `docs/delivery/roadmap.md` (SSOT) | named |
| delivery/qa.md | `docs/delivery/qa.md` | named |
| delivery/release.md | `docs/delivery/release.md` | named |
| delivery/open-decisions.md | `docs/DECISIONS.md` + Related | named |
| ux/*.md + PNG | `docs/ux/INDEX.md` pointers (no binary copy) | named |
| reference/* | `docs/reference/INDEX.md` pointers | named |
| assets/* | pointer via PROVENANCE / ux INDEX | named |
| SHA256SUMS.txt | cited in PROVENANCE | named |

## PAY-01…13 → owner REQ / delivery

| Task | Priority | Depends | Owner | Notes |
|------|----------|---------|-------|-------|
| PAY-01 | P0 | — | REQ-05 + reference/reuse + DECISIONS | license/reuse ledger |
| PAY-02 | P0 | 01 | REQ-02 | plugin skeleton / schema — **code Absent** |
| PAY-03 | P0 | 02 | REQ-01 + REQ-02 | Woo seams |
| PAY-04 | P0 | 02 | REQ-03 + REQ-04 | route registry |
| PAY-05 | P0 | 03,04 | REQ-03 | quotes |
| PAY-06 | P0 | 05 | REQ-03 | Ethereum USDC/USDT |
| PAY-07 | P0 | 05 | REQ-03 | TRON USDT |
| PAY-08 | P0 | 05 | REQ-03 | DOGE L1 |
| PAY-09 | P0 gate / deferred | 04,06 | REQ-01 P-03 + REQ-03 LOVE | disabled until author facts |
| PAY-10 | P1 | 03–08 | REQ-01 P-10 + ux INDEX | customer UX |
| PAY-11 | P1 | 04–08 | REQ-04 | merchant admin |
| PAY-12 | P0 | 02–11 | REQ-05 + delivery/qa | security/QA |
| PAY-13 | P0 | 12 | delivery/release | packaging gates |

**Coverage rule:** every kit row and every PAY-* has a named owner. Residual = plugin code Absent (Verified as-is).

## Product FR P-01…P-13

| ID | Owner REQ |
|----|-----------|
| P-01…P-13 | REQ-01 (product); seams also cited in 02–05 where architectural |
