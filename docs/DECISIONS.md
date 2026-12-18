# Decisions — doge-pay

**Updated:** `2026-12-18T13:14:18Z`  
**Inbound open-decisions:** [`../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/open-decisions.md`](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/open-decisions.md)  
**Policy:** Full decision body lives here (single SSOT). Do not invent production contracts or approved licenses.

## Fixed by author

Standalone DOGEstonia Pay; open-source; merchant-owned destinations; no gateway fee or central custody; asset + network selection; original logo/character; gentle DOGE-family gold, no overpromotion. LOVE is the author's own custom token on DogeOS, not a confirmed stablecoin.

## Proposed implementation defaults (reviewable)

PHP 8.1 minimum candidate, classic/Blocks/HPOS support, Action Scheduler, typed REST, dedicated tables and event-based claims, sandbox first, separate route enable, generic direct transfer where independently discoverable. These are engineering proposals, not prior author sign-off on exact implementation. Choose actual versions and provider stack after spike. No mandatory external service; some merchants will need provider credentials or a self-hosted indexer. A testnet may not provide the exact production issuer token; use local fixtures or verified test token without mislabeling.

## Required before release

- Preferred provider(s), address discovery capability and cost; supported wallets per network; quote source, rate freshness and rounding; chain-specific finality and late-review window; settlement and operational load tests.
- Verified issuer contracts/decimals and network identity; no guessed addresses.
- Dependency/source license compatibility; corresponding frontend source or replacement; DOGEstonia trademark/artwork public use terms.
- Supported WP/Woo/PHP matrix, retention/privacy and applicable merchant/token compliance review.
- LOVE remains disabled until author supplies contract, decimals, token behavior, quote policy and deploy network; verify DogeOS release and run separate acceptance suite.
- Artboards are visual proposals, not Figma or interactive implementation. They cover representative screens; complete exception behavior is defined in specs, not separately illustrated for every state.

## Process decisions (this workspace)

| ID | Decision | UTC |
|----|----------|-----|
| D-PROC-01 | Inbound kit read-only; project `docs/` is working SSOT | 2026-12-18T11:58:18Z |
| D-PROC-02 | REQ granularity 01–05 + delivery roadmap for PAY-* | 2026-12-18T11:58:18Z |
| D-PROC-03 | Binaries: pointer-to-inbound only | 2026-12-18T11:58:18Z |
| D-PROC-04 | Backlog stories: proposal gate before materialize | 2026-12-18T11:58:18Z |
| D-PROC-05 | Semantic fidelity: canon must hold material AC; inbound pointers only for binaries / intentional Residual | 2026-12-18T13:14:18Z |
