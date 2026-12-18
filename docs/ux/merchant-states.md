# Merchant UX — state sheet and implementation details

**Project canon:** `doge-pay/docs/ux/merchant-states.md` · **Updated:** `2026-12-18T13:14:18Z`  
**Traces inbound:** `DOGEstonia-Pay-Development-Kit-v1.0/ux/merchant-states.md`  
**Owner REQ:** REQ-04 · PAY-11

Companions (PNG — pointer-to-inbound only): Merchant-Admin-Artboard.png and Desktop-and-Payment-Review.png (review detail). Use WordPress admin navigation around this scoped interface; panels illustrate distinct screens, not simultaneous modal windows. Responsive at desktop and small admin screens; two-column forms collapse to one below 760px, table becomes stacked rows with labeled values. WP native inputs, keyboard focus, inline validation with actionable messages. Original logo at top; no unnecessary decorative text. Mascot appears only on setup success. Design uses demo values; no valid payment destinations or secrets.

| Artboard | State and interactions |
|---|---|
| M01 Setup | choose test/live context (test default), show steps: addresses, providers, review; explicit Continue. No automatic activation. |
| M02 Routes & addresses | list routes with asset+network, public destination entry, Validate (format and chain), Save draft, enable separate. DOGE gold accent; LOVE draft link disabled in checkout. On invalid: field-specific error and focus. On existing address edit: modal confirms old intents remain monitored. |
| M03 Custom assets | LOVE draft, DogeOS, contract/decimals/quote blank; disabled enable button until all deployment gates. Save editable draft; no inferred tokenomics. |
| M04 Providers & safety | network selector, endpoint, credential write-only, finality policy and quote validity; Test, result list, Save. No private-key input. |
| M05 Payments | table with filters and statuses, view row -> detail; order and event links. Show shown total as quoted/received in selected route unit; UTC. Paginate. |
| M06 Diagnostics / setup success | provider/worker/quote health, pending review count, export redacted report; setup summary and explicit enable after reviewed results. |

Additional required substate: payment detail shows quote, config version, old destination if edited, claim/finality, status history, recheck and note; manual-review action must not bypass independent validation. Setup step review: verify all receiving destinations (full printable copy), quote sources and environment, show disabled routes; explicit checkbox for merchant ownership and confirm activation. Errors include unsupported provider scan, endpoint blocked, network mismatch, invalid address, stale price, missing token metadata. On save conflict, reload latest config before retry. All field definitions in requirements/04-merchant.md. Status colors have text labels; no disabled control without reason. Secrets masked and never redisplayed. No real address/credential in visual. 
