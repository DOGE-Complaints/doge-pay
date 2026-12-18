# Customer states — responsive and exception design

**Project canon:** `doge-pay/docs/ux/customer-states.md` · **Updated:** `2026-12-18T13:14:18Z`  
**Traces inbound:** `DOGEstonia-Pay-Development-Kit-v1.0/ux/customer-states.md` (semantic body restored; PNG companions remain inbound pointers)  
**Owner REQ:** REQ-01 P-10 · PAY-10

Companions (PNG — pointer-to-inbound only): DOGEstonia-Pay-Customer-Checkout-Artboard-v0.1.png (six core states), Customer-Responsive-and-Exceptions.png (light/dark mobile, warning and pending states), Desktop-and-Payment-Review.png (desktop embedding). Visuals are static concepts; mock amounts and destinations are illustrative, no payable QR.

## Integration and layout
Woo checkout payment radio: “Pay with cryptocurrency” with original wordmark; place order normally before opening payment panel/order-pay; keep other gateways available. Desktop place payment card 440–520px beside order summary on order-pay, or centered if theme cannot support columns. Below 600px stack summary/card; 320px minimum viewport, 16px page padding, full-width controls, no horizontal overflow. Modal optional only if focus trap, close/resume and fallback order-pay work. Preserve order details and return link. Theme-scope CSS; avoid overwriting merchant typography/layout globally. Dark mode via theme preference with accessible tokens and neutral light chip behind original logo. Do not recolor original. 
## State inventory (text and behavior)
| State | Visible information / action |
|---|---|
| C01 Choose route | order total, asset + network together, enabled/healthy list; independent selected check, Continue disabled until selection |
| C02 Method | route and price context, wallet/direct only if supported, back |
| C03 Wallet | exact amount, network, recipient, time, fee disclosure, connect then submit via wallet; show connected address truncated with details |
| C04 Direct | exact amount + copy, recipient + copy, network warning, QR only if chain-compatible and same instruction; scan/copy fallback; expiry |
| C05 Waiting | waiting for transfer, quote countdown, optional tx hint, resume on refresh, do not resend if already broadcast |
| C06 Detected | original mascot as accent; independent detection and current confirmation evidence, no fake percentage |
| C07 Confirming | actual n/m or indeterminate if unavailable, background processing, can close |
| C08 Success | original mascot, network/amount/order ID, receipt and explorer; only server paid response |
| C09 Wallet missing | install compatible wallet or direct transfer; no unrelated wallet links |
| C10 Wrong network | show current vs required, user-triggered switch if supported, direct fallback |
| C11 Rejected/disconnected | no false payment; Retry/connect or back; if broadcast uncertain show reconcile instead |
| C12 Expired | “Quote expired. If you already sent funds, do not send again.” New quote and check previous payment |
| C13 Under/overpaid | show verified expected/received amounts, manual review or explicit safe remaining amount flow; no auto-refund |
| C14 Wrong asset/network | only when independently known; otherwise guidance to contact merchant, no recovery guarantee |
| C15 Duplicate/late | already assigned/late review; no automatic extra charge or order fulfillment |
| C16 Provider unavailable | status temporarily unavailable, continue background retries, keep quote deadline; do not state transfer failed |
| C17 Reorg/review | plain description, merchant contact/order ID, no claim of payment completion |
| C18 Order changed/cancelled/paid elsewhere | quote invalid, return to order; previous transfer review |
| C19 Resume | same scoped pending intent, no new quote if still valid; browser reload not destructive |

Use v0.1 spec visual tokens and original files. New dark surface #182534, ink #F0F4F7, border #425369, muted #B4C0CF, gold family #433A28 and #D7B978. Status uses text/icon as well as color. Minimum 44px targets, 4.5:1 normal text contrast, focus visible, status aria-live polite and errors assertive only when necessary. Copy feedback is accessible, no QR-only path. Route labels and amount readable at 200% zoom. Localization via WP i18n; preserve ticker/network identifiers. Display prices from intent API only, countdown server time adjusted. Use secure official explorer links built from registry, no arbitrary URL. LOVE shown in demo artboard only; live route hidden until approved. Dark/mobile illustration supplements, not overrides, the state table.
