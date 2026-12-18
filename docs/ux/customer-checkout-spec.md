# DOGEstonia Pay — Customer Checkout UX v0.1

**Project canon:** `doge-pay/docs/ux/customer-checkout-spec.md` · **Updated:** `2026-12-18T13:14:18Z`  
**Traces inbound:** `DOGEstonia-Pay-Development-Kit-v1.0/ux/DOGEstonia-Pay-Customer-Checkout-Spec-v0.1.md`  
Date: 2026-12-17 · Status: design proposal for review  
Companion PNG (pointer-to-inbound): DOGEstonia-Pay-Customer-Checkout-Artboard-v0.1.png

## Scope and approved decisions

Standalone WordPress / WooCommerce non-custodial payment plugin. Reuse CryptoPay's functional flow structure, not its proprietary visual identity. Asset and network in one selection; no forced account or wallet connection. Original DOGEstonia logo on every payment screen; original character only on key confirmation and success screens. Gentle warm gold for DOGE ecosystem entries; no preselection, false recommendations or financial incentives.

### Assets
- Native $DOGE — Dogecoin L1
- $LOVE — DogeOS custom token of DOGEstonia's own tokenomics. Planned; neither a native DOGE coin nor a confirmed stablecoin. No assumed peg, denomination, contract address, market rate or gas token behavior. Display a non-payable preview only in design/demo; production checkout hides the asset until merchant enables a verified deployment and the server has working quotation and settlement rules.
- USDC — Ethereum ERC-20
- USDT — Ethereum ERC-20
- USDT — TRON TRC-20

Token and network are inseparable. More EVM routes may be enabled by merchant configuration later. Never imply official DogeOS affiliation or use invented token contracts.

## Visual system
- Use supplied original DOGEstonia light-theme logo (WebP, transparent) intact. Append a small separate PAY product label rather than rewriting the logo.
- Use supplied original DogeEstonia Character.webp intact in v0.1, with a separate status indicator. Maintain cap with Estonian flag, D.O.G.E. shirt, tan trousers and recognizable facial expression. Optional new poses require separate author-approved art.
- Canvas #EDF1F4; surface #FFFFFF; ink #14283D; primary #173C64; muted #65778B; border #DDE4EA; DOGE/LOVE accent #FFFBEE / #E3D0A1 / #C3A157; success #27875F; warnings #FFF5DF / #7B561E.
- Open Sans, system sans fallback. Neutral default appearance suitable for embedding into a merchant's own theme. Brand assets and color contrast must be preserved in dark theme.
- Gold communicates family affiliation, not selected state. Selected state is independently indicated by check, border and accessible semantics. Never automatically select DOGE/LOVE.
- Heart in the concept is a placeholder for a future approved LOVE token icon; not an approved token logo. Other coin and wallet icon placeholders require approved/licensed production assets.
- Concept panels approximate responsive checkout width (474 px); future artboards to specify 320–480 px mobile, desktop checkout placement, dark theme and complete exception states. Use visible focus, semantic labels, keyboard navigation, adequate contrast and touch targets at least 44 CSS px.

## Flow and state contracts

1. **Asset & network selection.** Display order total and selectable merchant-enabled routes. Keep route labels explicit. Selecting route does not create a transaction. Continue requires valid selection; placeholder LOVE cannot be selected.
2. **Method selection.** Show chosen route and order amount. Offer compatible wallet connection or direct transfer; do not show unsupported methods. Back navigation preserves order but must recreate quote when route or price changes.
3A. **Wallet payment.** Only show wallet connectors compatible with selected network. Show exact quoted token amount, network, recipient, expiry, and fee disclosure before requesting signature. Customer authorizes only inside own wallet. A wallet signature/broadcast never alone means payment succeeded. User cancellation resumes payment without creating false success. Unknown RPC response remains pending until reconciled.
3B. **Direct transfer.** Show merchant receiving address, exact token amount, network, quote deadline and a QR encoding only the correct network-compatible payment instruction. Copy amount/address independently with accessible feedback. Warn that chain and token must match. Avoid requiring users to submit transaction hash where reliable automatic detection is available. If ambiguous, offer manual reconciliation/recovery rather than marking paid. QR and address in artboard are deliberately non-payable placeholders.
4. **Confirmation.** Show payment detected only after independent evidence. Show real confirmation policy/status; use indeterminate progress if no reliable percentage is available. Verify recipient, token, amount and network on server; record payment evidence once, update independently even if browser closes. Confirmation and status updates must be resilient to unavailable RPC, restarts and reorgs.
5. **Success.** Render only after server's acceptance policy; show amount, token, network, order ID, link to order and transaction details. Successful payment is distinct from fulfillment/shipping completion. Character remains a friendly accent, not authority for status.

## State gaps for next artboard
Wallet unavailable; wrong network; disconnected or rejected signature; awaiting transfer; pending vs confirmed; expired quote; underpaid, overpaid, wrong asset/network, duplicate transfer, late transfer; RPC unavailable, reorg and manual review; zero-payable order; customer reload; return to existing order. Never expose private keys or request seed phrase. Test/demo and mainnet must be visibly separated.

## Acceptance checks
1. Exact original brand files used without redesign.
2. $LOVE correctly labeled DogeOS custom token, planned and disabled until approved.
3. Network always explicit, independent selected indicator, no preferred route auto-selection.
4. Both routes converge to independent on-chain verification and WooCommerce payment confirmation.
5. Real checkout displays recipient and exact amount prior to transfer, copy and QR use same quote record.
6. No payment action, real address, financial quote, or working QR is present in design artifact.
7. Subsequent mobile/dark/exception artboards validated independently before implementation.

## Reference
BeycanPress: https://beycanpress.com/cryptopay-lite-payment-process-visual-explanation/
