# Static upstream audit and selective reuse map

**Project canon:** `doge-pay/docs/reference/reuse-boundaries.md` · **Updated:** `2026-12-18T13:14:18Z`  
**Traces inbound:** `DOGEstonia-Pay-Development-Kit-v1.0/reference/reuse-map.md`  
**Owner:** PAY-01 · REQ-05

Scope: downloaded Lite 2.4.2 distribution, PHP + integration JS + manifest inspection; no dynamic penetration testing or runtime claims. Source paths relative to cryptopay-wc-lite/ inside included ZIP. Preserve behavioral structure where it meets new requirements; not a blind rename/fork.

| Upstream location | Observed responsibility | DOGEstonia action | Priority |
|---|---|---|---|
| cryptopay-wc-lite.php, app/Loader.php, app/Services/Initialize.php | WP bootstrap, hooks, PHP requirements and declarations | adapt minimal lifecycle/conditional loading; rename namespace, text domain, identifiers; retest HPOS/Blocks | P0 |
| app/WooCommerce/Gateway/CryptoPay.php, Register.php, Blocks/CryptoPay.php | gateway registration and Woo classic/Blocks integration | selectively adapt interfaces/hooks after review; distinct ID, own settings UI, no upstream CSS | P0 |
| app/WooCommerce/Services/Payment.php (init L70, checkoutValidation L391, paymentFinished L650), Checkout.php, Details.php | order context/validation/completion/receipt | reuse Woo order lifecycle pattern; replace completion with independent evidence/outbox; verify order currency, totals, guest ownership, order-pay | P0 |
| app/RestAPI.php (init L108, resolveNetworkAndCurrency L190, initPayment L219, createTransaction L243, paymentFinished L380, verifyPendingTransactions L602) | REST lifecycle, server-side order/quote and hash verification | adapt route boundaries/authorization patterns; replace EVM-only hash regex and client payload contract; explicit per-intent authorization/idempotency | P0 |
| app/Helpers.php (resolveNetwork L347, resolveCurrency L370) | server-side configured network and currency resolution; EVM-specific network | adapt allowlist principle; replace with immutable chain/asset registry | P0 |
| app/Helpers.php (issueQuote L436) | transient quote, matching uniqueness adjustment | reuse server-authoritative quote idea; replace float/transient/random with transactional reservation and atomic units | P0 |
| app/Helpers.php (claimTransactionHash L752) | atomic INSERT IGNORE via options for hash claim | reuse atomic uniqueness idea, not storage/hash-only key; chain+event identity and claims table | P0 |
| app/Services/Verifier.php L90, L178–325 | RPC verifies transaction status, real ERC20 Transfer log contract+recipient, amount, quoted time, block confirmations | reuse verification logic concept; port safe token parsing only after review; remove float result/comparison, namespace event, canonical block checks and reorg handling, distinct TRON/DOGE adapters | P0 |
| app/Provider.php, app/Settings/EvmChains.php | EVM provider and network/asset configuration | reuse EVM library only if vetted; abstraction must not assume EVM; custom registry + provider capabilities | P0 |
| app/Services/Converter.php L30 | price conversion returns float | replace with exact precision, explicit rates/TTL/staleness | P0 |
| app/Services/Cron.php, Verifier.php L57, L326 | background retry/verification, batch and pending records | reuse background concept; Action Scheduler, cursor scanning, backoff, leases and late evidence | P0 |
| app/Models/AbstractTransaction.php, OrderTransaction.php | transaction persistence | adapt field semantics, new storage with idempotent claims and quote versions | P0 |
| app/Payment.php L239, views/ | payment configuration/render/init | reuse stage structure only; own components and API contract | P1 |
| src/js/main.js, checkout.js, blocks.js, instant.js | integration JS | inspect and adapt minimal Woo bridge only, remove upstream brand and payload trust | P1 |
| assets/js/app.min.js | bundled primary payment frontend (no complete original app build source established) | do not copy; rebuild accessible brand UI from specification | P0 |
| app/Pages/SetupWizard.php, TransactionPage.php, DebugLogs.php, app/Settings/Settings.php | onboarding, journal and settings | use feature inventory, new merchant UI and permissions | P1 |
| app/PluginHero/Helpers/Feedback.php L191–246, app/PluginHero/ | framework and activation/deactivation/feedback API calls | exclude telemetry and vendor licensing/promotions; minimal WP APIs instead; audit all outbound endpoints | P0 |
| app/Services/Discounts.php, ReminderEmail.php, app/Pages/Integrations.php | optional extras | defer, no discount/upsell or marketing mail in MVP; Woo standard order communication | P2 |

## Key gaps and regression evidence
- Verifier uses BigInteger internally, then toFloat in getReceivedTokenAmount; exact equality is unsafe for money at scale. Keep atomic integer values through compare.
- EVM receipt check deliberately rejects approvals and wrong contract. Preserve this guard, introduce event-level claim and finality/reorg awareness.
- REST requires EVM-style 0x transaction hash and provider is EVM-specific; cannot map Tron or UTXO with label changes alone.
- Quote uniqueness is transient-based; concurrent allocation and late transfers require durable reservations.
- Hash claim lacks a chain/event namespace; a single transaction may contain separate valid outputs/logs. Claim individual evidence and avoid cross-order replay.
- Frontend bundled asset is not an adequate source basis for maintainable redesign. Include original package but rebuild UI.
- Upstream readme changelog 2.4.1/2.4.2 includes security fixes: browser trust, duplicate claims, nonce/SQL, ERC20 approval-versus-transfer, order totals and checkout sequence. Treat these as regression test topics, not proof of security.
- CryptoPay Lite provides concrete EVM/Woo pieces; TRON, Dogecoin and DogeOS custom-token support require independently implemented and tested adapters. No claim that commercial add-ons have been examined.

## Reuse procedure
Create a fresh repository with new namespace; record upstream commit/release and file-level attribution, diff each reused function; test before integrating; preserve license notices. Selectively adapt, do not vendor entire plugin framework. Maintain a ledger: path/symbol | reuse verb | upstream license | local path | change summary | test IDs. Dependency inventory generated from composer.lock accompanies this audit; review actual JS build dependency sources before release.
