# Decisions — doge-pay

**Updated:** `2026-12-18T11:58:18Z`  
**Inbound open-decisions:** [`../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/open-decisions.md`](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/open-decisions.md)

## Fixed by author (from kit)

- Standalone DOGEstonia Pay; open-source; merchant-owned destinations
- No gateway fee / central custody; asset + network selection
- Original logo/character; gentle DOGE-family gold; no route preselection
- LOVE = author custom token on DogeOS — **not** a confirmed stablecoin; live route gated

## Proposed defaults (reviewable — not invent as locked)

PHP 8.1+ candidate, classic/Blocks/HPOS, Action Scheduler, dedicated tables, sandbox first — engineering proposals in kit. Pin versions after spike.

## Required before release (do not invent)

Provider stack, issuer contracts/decimals, wallet matrix, quote source, finality, license/compatibility, WP/Woo/PHP matrix, LOVE activation evidence — see inbound open-decisions.

## Process decisions (this workspace)

| ID | Decision | UTC |
|----|----------|-----|
| D-PROC-01 | Inbound kit read-only; project `docs/` is working SSOT | 2026-12-18T11:58:18Z |
| D-PROC-02 | REQ granularity 01–05 + delivery roadmap for PAY-* | 2026-12-18T11:58:18Z |
| D-PROC-03 | Binaries: pointer-to-inbound only | 2026-12-18T11:58:18Z |
| D-PROC-04 | Backlog stories: proposal gate before materialize | 2026-12-18T11:58:18Z |
