# QA matrix and acceptance — doge-pay (project SSOT)

**Updated:** `2026-12-18T13:30:28Z`  
**Traces inbound:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/qa.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/qa.md)  
**Agent contract:** [`../IMPLEMENTATION-CONTRACT.md`](../IMPLEMENTATION-CONTRACT.md)

Test in an isolated / disposable WordPress site, local fixtures and supported testnet. Use test wallets with **no substantial funds**. **No real payments in test** (kit AGENTS / implementation contract). Baseline automated QA does not require live mainnet payment and must not use real funds. Record environment, WP/Woo/PHP versions, route, fixture ID, actual/expected, evidence, PASS/FAIL/BLOCKED. **No results below are preclaimed.** Plugin Absent → all Q* = not run.

| ID | Requirement / task | Scenario and expected result |
|----|--------------------|------------------------------|
| Q01 | P-01 PAY-02 | install/activate/deactivate/reactivate, Woo absent safe notice, no unwanted outbound calls, migration/backup and retention |
| Q02 | P-01 PAY-03 | classic, Blocks, HPOS on/off, guest/logged-in order-pay, order total taxes/shipping/coupons exact, free order native Woo |
| Q03 | P-02 PAY-04 | four canonical routes; malformed/network-crossed address rejected, disabled hidden, test/live isolation |
| Q04 | P-03 PAY-09 | LOVE draft cannot create live intent even forged API, no guessed contract/rate or stablecoin label |
| Q05 | P-04 PAY-06–08 | every enabled route direct exact destination/amount/QR decoded against intent; supported wallet only, no silent network switch |
| Q06 | P-05 PAY-11 | save/validate/test distinct; bad address, chain mismatch, stale provider, insufficient scan capability → blocked enable |
| Q07 | P-05 PAY-04 | change recipient after quote; old intent still detects old address; disable stops new quotes only |
| Q08 | P-06 PAY-05 | decimal edge cases, large/small amounts, stale/unavailable rates, depeg, expiry, order revision mismatch, rounding and reservation disclosed |
| Q09 | P-06 PAY-05 | parallel shared-address identical orders: reservations distinct or explicit failure, never ambiguous assignment |
| Q10 | P-07 PAY-06 | successful ERC20 Transfer; failed receipt, approval-only, wrong token, receiver, amount, chain, log index rejected |
| Q11 | P-07 PAY-07 | TRC20 real transfer, success, solid/final confirmation, base58/hex equivalence; event mismatch, failed result and duplicate page rejected |
| Q12 | P-07 PAY-08 | DOGE output matching, multi-output and multi-order tx, wrong vout/script, unconfirmed vs mined, reorg |
| Q13 | P-07 PAY-12 | browser closed, reload, transient RPC errors, job retry, provider lag and lost cursor → recover, no false failure/paid |
| Q14 | P-07 PAY-12 | late/expired/cancelled, partial, excess, wrong network, duplicate and conflicting event → review or safely attributable wait |
| Q15 | P-08 PAY-12 | concurrent claim same event across orders; only one claim; same tx on different chains independent; same tx different logs outputs handled |
| Q16 | P-08 PAY-12 | crash after claim before outbox, after Woo payment_complete before outbox ack, repeated worker, alternative payment and changed/cancelled order; no duplicate fulfillment, reconcile |
| Q17 | P-08 PAY-12 | pre-finality reorg returns review/pending; post-paid reorg alerts, preserves fulfillment evidence |
| Q18 | P-09 PAY-11 | journal status filters, evidence, note/recheck, CSV escape, capability gates, diagnostics redaction, refund not automated |
| Q19 | P-10 PAY-10 | no route preselection, network visible, exact assets, gold distinct from selection, keyboard focus, screen-reader status, 320/375/480/desktop and dark |
| Q20 | P-10 PAY-10 | wallet cancel/disconnect/no wallet, wrong network, copy feedback, expired quote, outage, direct transfer fallback, no payment success from signature |
| Q21 | P-11 PAY-12 | inspect outbound requests, no unsolicited telemetry; test no secret in HTML, JS, REST, errors or export |
| Q22 | P-13 PAY-12 | IDOR, nonce/CSRF, admin capability, unauthenticated hints, XSS, SQL injection, SSRF, DNS rebinding/redirect, rate limit, data size |
| Q23 | P-12 PAY-13 | source and build reproducible, dependency audit/license notices, no upstream opaque app or marks, clean ZIP installs |
| Q24 | P-13 PAY-13 | operator restore, scheduler lag alert, expiry scan policy, route activation checklist, incident drill |
| Q25 | P-03 PAY-09 | pending author contract/decimals/quote/network/finality → activation BLOCKED; future test-only suite expanded before live |

**Ownership bands (traceability, not scenario substitution):**

| Band | IDs | Notes |
|------|-----|-------|
| Install / Woo | Q01–Q02 | P-01 · PAY-02/03 |
| Routes / LOVE gate | Q03–Q04 | P-02/P-03 · PAY-04/09 |
| Direct/wallet payment | Q05 | P-04 · PAY-06–08 (not quote/match) |
| Merchant config / addresses | Q06–Q07 | P-05 · PAY-11/04 |
| Quote / reservation | Q08–Q09 | P-06 · PAY-05 |
| Chain evidence | Q10–Q17 | P-07/P-08 · PAY-06…12 |
| Merchant / UX | Q18–Q20 | P-09/P-10 · PAY-10/11 |
| Security / release | Q21–Q25 | P-11…P-13 · PAY-12/13 |

**Release acceptance:** Q01–24 PASS with artifacts; Q25 disabled-state PASS / live LOVE BLOCKED intentionally. Any unresolved high severity payment/auth/secret issue blocks release. Explicitly document supported wallet matrix, provider limits, confirmation policies, performance measurements and remaining risks.
