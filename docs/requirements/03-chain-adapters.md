# 03 — Chain adapters, pricing & matching (DOGEstonia Pay)

**Date (UTC):** `2026-12-18T13:14:18Z`  
**REQ doc:** Draft  
**Program Soft:** —  
**Profile:** `doge-pay` · focus `doge-pay`  
**Inbound source:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/03-chain-adapters.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/03-chain-adapters.md)  
**Related:** [`01-product.md`](01-product.md) · [`02-architecture.md`](02-architecture.md) · [`04-merchant.md`](04-merchant.md) · [`05-security.md`](05-security.md) · roadmap [`../delivery/roadmap.md`](../delivery/roadmap.md) · remediation [`../analysis/2026-12-18-inbound-semantic-fidelity-remediation.md`](../analysis/2026-12-18-inbound-semantic-fidelity-remediation.md)  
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

| ID | Chain / asset | Mainnet status in spec | Wallet / direct |
|----|---------------|------------------------|-----------------|
| usdc-ethereum | Ethereum chain ID 1, USDC ERC-20 | planned required | compatible EVM wallet / indexed transfer |
| usdt-ethereum | Ethereum chain ID 1, USDT ERC-20 | planned required | same |
| usdt-tron | TRON mainnet, USDT TRC-20 | planned required | compatible TRON wallet / indexed transfer |
| doge-dogecoin | Dogecoin L1, native DOGE (8 decimals) | planned required | compatible wallet if validated / address or payment URI |
| love-dogeos | DogeOS, author-defined custom token | feature-gated, not payable | only after verified deployment |

Never identify token by ticker alone. Ethereum/TRON stablecoin contract addresses/decimals must be verified against issuer and chain, pinned in reviewed registry with source and change history; test fixtures separate. Merchant cannot override canonical token via browser. No automatic trust of token metadata. Use official issuer source links at implementation; do not infer availability/legality from ticker. Native DOGE is distinct from DogeOS gas.

---

## 3. Adapter interface (AC)

Capabilities: `validateNetwork()`, `validateRecipient()`, `getAssetMetadata()`, `getHealth()`, `buildPaymentInstruction(intent)`, `normalizeTxHint()`, `scanEvidence(scope,cursor)`, `verifyEvidence(event, intent)`, `getFinality(event)`, `explorerLink(event)`. Read-only network operations server-side. Wallet-specific connector invokes user wallet client-side with canonical snapshot; no server signing. Adapter returns typed transient/permanent/error result; no raw RPC response to public. Validate chain identity and environment on every provider configuration and periodically. Configure minimum confirmations/finality per chain with conservative defaults justified by deployment risk; don't use one threshold for all. Health checks and periodic chain validation are mandatory before route enable.

### EVM

Use chain ID pinning, successful receipt, canonical block hash, ERC-20 Transfer log with expected contract, recipient indexed topic and amount base units; if sender is not known do not require it. Validate event/log index and exact contract, reject approvals, spoofed ticker, arbitrary calldata, failed receipts, native transfers against ERC-20 quote. Scan bounded block ranges by token/recipient or indexer, rescan recent nonfinal blocks. Record log index; multiple logs in a transaction can belong to distinct payments; never claim whole tx when per-event possible. Wallet switch/add chain only with verified settings, request direct transfer transaction (not blanket allowance), canonical token/recipient/amount, no unrelated signature. Approval, calldata or wallet signature are not payment evidence.

### TRON

Validate address checksum and canonical representation, network identity; convert hex/base58 representations with audited library. TRC-20 contract, successful transaction and actual Transfer event, recipient/event index/amount, confirmed/solid-state policy and block identity. Don't treat wallet broadcast or energy estimate as settlement. Account for bandwidth/energy and wallet fee disclosure. Use indexed transfer feed or bounded provider-supported event scans; test provider event pagination, duplicates and gaps. Separate adapter, not EVM address/hash regex.

### Dogecoin

Native UTXO; verify specific tx output (txid:vout), script/address and integer satoshi-equivalent amount, inclusion, block confirmations, reorg handling. Mempool is detected only (not confirmation). Watch-only per-order addresses preferred if merchant can safely allocate/import change-free receiving addresses via tested interface (no private key; do not expose xpub publicly; address gap/recovery documented). Otherwise fixed address + reservation or manual reconciliation. Dogecoin Core/watch-only indexer or vetted provider; generic public JSON-RPC endpoint may not support reliable address-history discovery; do not enable automatic route without working scan capability. Wallet integration only if supported and tested; direct pay does not depend on wallet connector. Dogecoin fees paid by sender.

### DogeOS / LOVE

Planned EVM-style adapter only after official network details verified. DogeOS developer testnet candidate per official documentation: chain ID `6281971`, RPC `https://rpc.testnet.dogeos.com/` — **RE-VERIFY BEFORE IMPLEMENTATION**; testnet only, no presumed mainnet. DOGE gas is separate from LOVE. Activation gate: deployed canonical contract and decimals from author, supported network ID and RPC, explorer, audited transfer behavior (fee-on-transfer/rebase/blacklist implications), quote source approved by author, network fee instrument, confirmation policy, wallet and direct detection QA, disclosure. No guessed peg, rate, logo, or token issuance task. Future external stablecoin support is a distinct registry route, not a rename of LOVE.

---

## 4. Quote rules (AC)

Woo order total and currency are authoritative; fiat minor units from Woo currency precision, no float conversions. Price source timestamp max age configured, explicit rate currency and direction, rational conversion, deterministic rounding (round up one atomic unit if needed), inclusive TTL and UTC clock. Stablecoin rates must use approved source/fixed merchant policy with explicit depeg risk, no silent 1 USD assumption. LOVE custom quote rate may be configured by authorized merchant/author only after approval and transparent disclosure; absent/unreliable rate hides route. No hidden fee. Fees charged outside quoted merchant amount where chain semantics allow. Requote expired intent, preserve old scan and late-evidence linkage. Order revision changes invalidate presentation of old quote.

---

## 5. Matching (AC)

A transaction hint never proves assignment. For watch-only unique recipient, match by route+recipient+time/window and exact due amount; multiple evidence events only if attribution is unambiguous. For shared recipient, require atomic unique reservation of exact quoted amount per route/recipient during active and late detection window; disclose any minimal amount adjustment, bounded by configured tolerance; no random/non-atomic fallback or reuse until policy releases. Prioritize unique recipient; if quote uniqueness impossible or exceeds tolerance refuse quote or use explicit manual reconciliation. Do not infer identity based on sender or same amount if two intents could match. Never accept payments from before scan lower bound; late, partial, excess, wrong asset/network, repeated transfers or conflicting claims go to review unless a documented safe deterministic policy applies. A wrong-network payment may not be discoverable and customer should contact merchant; no recovery guarantee.

---

## 6. Execution mapping

PAY-04…PAY-09 (registry, quotes, ETH, TRON, DOGE, LOVE gate).
