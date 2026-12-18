# 03 — Chain adapters, pricing & matching (DOGEstonia Pay)

**Date (UTC):** `2026-12-18T11:58:18Z`  
**REQ doc:** Draft  
**Program Soft:** —  
**Profile:** `doge-pay` · focus `doge-pay`  
**Inbound source:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/03-chain-adapters.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/03-chain-adapters.md)  
**Related:** [`01-product.md`](01-product.md) · [`02-architecture.md`](02-architecture.md) · [`04-merchant.md`](04-merchant.md) · [`05-security.md`](05-security.md) · roadmap [`../delivery/roadmap.md`](../delivery/roadmap.md)  
**Scope lock:** Registry, adapter interface, EVM/TRON/DOGE/LOVE, quote rules, matching. Merchant screens → REQ-04.  
**name ≠ create:** Do not invent issuer contracts, pegs, or LOVE mainnet facts.

---

## 0. Verified as-is

| Seam | Fact |
|------|------|
| Adapters / registry | **Absent** |
| Quote provider integration | **Absent** |
| LOVE live route | **Forbidden** until author gate |

---

## 1. Purpose

Versioned route registry with per-chain adapters that produce payment instructions and independently scanned evidence; quotes from Woo total with deterministic rounding; unambiguous matching or explicit review.

---

## 2. Route registry (AC)

| ID | Chain / asset | Mainnet in spec | Methods |
|----|---------------|-----------------|---------|
| usdc-ethereum | Ethereum 1 / USDC ERC-20 | planned required | wallet / direct |
| usdt-ethereum | Ethereum 1 / USDT ERC-20 | planned required | wallet / direct |
| usdt-tron | TRON / USDT TRC-20 | planned required | wallet / direct |
| doge-dogecoin | Dogecoin L1 / native DOGE (8 dec) | planned required | wallet if validated / direct |
| love-dogeos | DogeOS / author token | feature-gated | only after verified deployment |

Never identify token by ticker alone. Pin verified contract/decimals with source history. Merchant cannot override canonical token via browser.

---

## 3. Adapter interface (AC)

Capabilities: `validateNetwork`, `validateRecipient`, `getAssetMetadata`, `getHealth`, `buildPaymentInstruction`, `normalizeTxHint`, `scanEvidence`, `verifyEvidence`, `getFinality`, `explorerLink`. Read-only server network ops; no server signing. Typed errors; no raw RPC to public.

### Chain notes (summary)

- **EVM:** chain ID pin; successful receipt; ERC-20 Transfer log exact contract/recipient/amount/index; reject approvals/wrong token/failed receipts.
- **TRON:** checksum/canonical address; TRC-20 Transfer; solid/final policy; separate from EVM regex.
- **Dogecoin:** UTXO txid:vout; watch-only preferred; no xpub public; no enable without working scan.
- **LOVE:** EVM-style only after verified network/contract/decimals/quote/finality/QA; testnet candidate must be re-verified; no guessed peg.

---

## 4. Quote rules (AC)

Woo order total/currency authoritative. Max rate age; rational conversion; round up one atomic if needed; inclusive TTL UTC. No silent 1:1 USD peg. No hidden fee. Order revision invalidates presented quote. Requote preserves late-evidence linkage.

---

## 5. Matching (AC)

Tx hint never proves assignment. Unique recipient preferred. Shared recipient → atomic reservation of exact quoted amount or refuse/manual. Never match before scan lower bound. Partial/excess/wrong/conflict → review unless documented safe policy.

---

## 6. Execution mapping

PAY-04…PAY-09 (registry, quotes, ETH, TRON, DOGE, LOVE gate).
