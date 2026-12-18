# Kit → project coverage matrix (semantic)

**UTC:** `2026-12-18T13:30:28Z`  
**Inbound:** `docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/`  
**Remediation:** [`2026-12-18-inbound-semantic-fidelity-remediation.md`](./2026-12-18-inbound-semantic-fidelity-remediation.md) · agents [`2026-12-18-inbound-agents-contract-remediation.md`](./2026-12-18-inbound-agents-contract-remediation.md)  
**Locks:** [context-lock](./2026-12-18-inbound-kit-process-context-lock.md) U3/U4

## Legend (semantic fidelity)

| Status | Meaning |
|--------|---------|
| **Present** | Material requirements from kit are in project canon body (not only a pointer) |
| **Partial** | Some material units missing or shortened |
| **Absent** | Material unit missing from working canon |
| **Distorted** | Canon wording stronger/weaker or misclassified vs kit |
| **Residual** | Intentional: binaries stay pointer-to-inbound; plugin code Absent |

**Rule:** Named path ≠ Present. Structural row existence is not semantic coverage. Prior wave used Status=`named` — **revoked** as completeness proof (VAL FAIL 2026-12-18).

---

## Kit files → project targets

| Kit path | Project target | Status | Notes |
|----------|----------------|--------|-------|
| README.md | `docs/README.md` + `docs/PROVENANCE.md` | Present | process framing |
| AGENTS.md | `docs/IMPLEMENTATION-CONTRACT.md` | Present | VAL-R02-01; mandatory coding-agent pre-read; not pointer-only |
| requirements/01-product.md | `docs/requirements/01-product.md` | Present | FIX-01 |
| requirements/02-architecture.md | `docs/requirements/02-architecture.md` + thin `architecture/00-overview.md` | Present | FIX-02; overview remains thin by design |
| requirements/03-chain-adapters.md | `docs/requirements/03-chain-adapters.md` | Present | FIX-03 |
| requirements/04-merchant.md | `docs/requirements/04-merchant.md` | Present | FIX-04 |
| requirements/05-security.md | `docs/requirements/05-security.md` | Present | FIX-05 |
| delivery/roadmap.md | `docs/delivery/roadmap.md` | Present | FIX-08 exit gates restored |
| delivery/qa.md | `docs/delivery/qa.md` | Present | FIX-07 Q01–Q25 scenarios |
| delivery/release.md | `docs/delivery/release.md` | Present | FIX-08 |
| delivery/open-decisions.md | `docs/DECISIONS.md` | Present | full body; no second SSOT file |
| ux/*.md | `docs/ux/customer-states.md`, `merchant-states.md`, `customer-checkout-spec.md` | Present | FIX-06 |
| ux/*.png | `docs/ux/INDEX.md` pointers | Residual | intentional binary pointer |
| reference/reuse-map.md | `docs/reference/reuse-boundaries.md` | Present | FIX-08 |
| reference/provenance.md | `docs/reference/provenance.md` | Present | FIX-08 |
| reference/*.zip, *.csv | `docs/reference/INDEX.md` pointers | Residual | intentional |
| assets/* | pointer via UX INDEX / PROVENANCE | Residual | intentional |
| SHA256SUMS.txt | cited in PROVENANCE | Present | citation |

---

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
| PAY-10 | P1 | 03–08 | REQ-01 P-10 + ux canon | customer UX |
| PAY-11 | P1 | 04–08 | REQ-04 | merchant admin |
| PAY-12 | P0 | 02–11 | REQ-05 + qa | security/QA |
| PAY-13 | P0 | 12 | release | packaging |

**Coverage rule:** every kit row and every PAY-* has a named owner **and** semantic Status Present (or intentional Residual). Plugin/runtime code Residual = Absent (Verified as-is).

---

## Intentional Residual (allowed)

1. PNG/webp artboards and brand binaries — pointer-to-inbound only.  
2. CryptoPay ZIP + composer CSV — pointer-to-inbound only.  
3. Plugin PHP / migrations / REST implementation — Absent until implement wave.  
4. Thin `architecture/00-overview.md` — pointer into REQ-02; not a second SSOT for data model.
