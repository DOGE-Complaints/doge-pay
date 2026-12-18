# Provenance — DOGEstonia Pay Development Kit

**UTC:** `2026-12-18T13:30:28Z`  
**Policy (U2):** project docs = canonical working SSOT; inbound kit = immutable handoff / anti-drift. Binaries stay in inbound (no copy into `doge-pay/`).

## Implementation agent contract (working SSOT)

| Field | Value |
|-------|-------|
| Canon | [`IMPLEMENTATION-CONTRACT.md`](./IMPLEMENTATION-CONTRACT.md) — mandatory before PAY / PHP |
| Kit source (provenance only) | [AGENTS.md](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/AGENTS.md) |

Coding agents must follow the **canon** path, not rely on inbound-only AGENTS text.

## Inbound package

| Field | Value |
|-------|-------|
| Path | [`docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/`](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/) |
| Kit README | [README.md](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/README.md) |
| Agent boundaries (inbound original) | [AGENTS.md](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/AGENTS.md) |
| Checksums file | [SHA256SUMS.txt](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/SHA256SUMS.txt) |
| Upstream ZIP provenance | [reference/provenance.md](./reference/provenance.md) (canon) · inbound pointer for ZIP |

## Rules

1. **Do not edit** inbound kit files in process waves unless OP explicitly opens an inbound-edit wave.
2. Project REQ/delivery may restate kit content in peer REQ style; conflicts → stop and ask OP (inbound wins for handoff intent until OP rewrites).
3. Verify ZIP hash from provenance before any reuse wave (PAY-01); do not invent license outcomes.
4. Brand assets: inbound `assets/` — pointer only; trademark policy = author decision (kit open-decisions).

## Coverage

Full kit→project map: [analysis/2026-12-18-kit-coverage-matrix.md](./analysis/2026-12-18-kit-coverage-matrix.md)
