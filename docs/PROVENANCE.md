# Provenance — DOGEstonia Pay Development Kit

**UTC:** `2026-12-18T11:58:18Z`  
**Policy (U2):** project docs = canonical working SSOT; inbound kit = immutable handoff / anti-drift. Binaries stay in inbound (no copy into `doge-pay/`).

## Inbound package

| Field | Value |
|-------|-------|
| Path | [`docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/`](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/) |
| Kit README | [README.md](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/README.md) |
| Agent boundaries | [AGENTS.md](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/AGENTS.md) |
| Checksums file | [SHA256SUMS.txt](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/SHA256SUMS.txt) |
| Upstream ZIP provenance | [reference/provenance.md](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/reference/provenance.md) |

## Rules

1. **Do not edit** inbound kit files in process waves unless OP explicitly opens an inbound-edit wave.
2. Project REQ/delivery may restate kit content in peer REQ style; conflicts → stop and ask OP (inbound wins for handoff intent until OP rewrites).
3. Verify ZIP hash from provenance before any reuse wave (PAY-01); do not invent license outcomes.
4. Brand assets: inbound `assets/` — pointer only; trademark policy = author decision (kit open-decisions).

## Coverage

Full kit→project map: [analysis/2026-12-18-kit-coverage-matrix.md](./analysis/2026-12-18-kit-coverage-matrix.md)
