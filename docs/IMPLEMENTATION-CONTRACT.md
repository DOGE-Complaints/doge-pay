# Implementation contract — DOGEstonia Pay

**Project canon:** `doge-pay/docs/IMPLEMENTATION-CONTRACT.md`  
**Updated:** `2026-12-18T13:30:28Z`  
**Traces inbound:** [`DOGEstonia-Pay-Development-Kit-v1.0/AGENTS.md`](../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/AGENTS.md)  
**Status:** Mandatory pre-read for any coding / PAY / P3 agent before generating plugin code  
**Profile:** `doge-pay` · Soft≠Live · plugin PHP **Absent** until OP implement wave

---

## Task

Deliver DOGEstonia Pay using the **project documentation canon** as working source of truth (this repo’s `docs/`), with the inbound Development Kit as immutable handoff provenance.

**Before generating code, read:**

1. [README.md](./README.md) and this contract  
2. All requirements — [requirements/INDEX.md](./requirements/INDEX.md)  
3. UX artboard/spec pairs — [ux/INDEX.md](./ux/INDEX.md) (text in-repo; PNG pointers to inbound)  
4. Roadmap — [delivery/roadmap.md](./delivery/roadmap.md)  
5. QA — [delivery/qa.md](./delivery/qa.md)  
6. Source reuse map — [reference/reuse-boundaries.md](./reference/reuse-boundaries.md)  

Check the original upstream ZIP hash and license ([reference/provenance.md](./reference/provenance.md); ZIP pointer in [reference/INDEX.md](./reference/INDEX.md)). Never install upstream on a production site for inspection. Extract locally; make a **symbol map** and record per-file reuse decisions with upstream attribution. Do not copy upstream visual identity or premium functionality/code from inaccessible sources.

---

## Non-negotiable boundaries

- Merchant custody only, no keys/seed phrases, no mandatory DOGEstonia account, no plugin surcharge, no central payment intermediary.
- Woo order total, quote, canonical asset/network/recipient and verification authority are server-side. Never mark paid from client receipt or wallet signature.
- Separate DOGE native L1, USDC Ethereum, USDT Ethereum, USDT TRON, and deferred DogeOS $LOVE custom-token route. Keep $LOVE hidden in live checkout until deployment, quote source, finality, fee model and test suite are approved. Do not invent values.
- Preserve exact supplied logo and mascot; distinct interface, soft gold accents, no route preselection. Merchant and buyer screens must match specs; **report any deviation** from UX specifications.
- Use integer base units, immutable quote snapshots, unique evidence claims, idempotent fulfillment, independent confirmation and reorg/manual review.
- Keep secrets out of repo, screenshots, browser and logs; **no real payments in test**. Use a disposable WP site and testnet or local fixtures.
- Do not claim production-readiness, audited status or Woo compatibility until gates have evidence. **No silent substitution of missing provider data** — notify / stop and ask.
- Use **one feature slice at a time**; update decision log ([DECISIONS.md](./DECISIONS.md)), requirement IDs and tests. **Stop for author decision** on license conflict, changed tokenomics or custody model. Derive routine implementation choices, document them, avoid speculative services/contracts.

---

## Workflow

PAY-01 through PAY-13 in [delivery/roadmap.md](./delivery/roadmap.md); run targeted tests at each step.

**After each slice report:**

- changed files  
- tests and failures  
- unresolved questions  
- next step  

Keep source, reproducible build instructions and licenses together. Pin dependency versions. Do not reuse opaque binaries without reviewing provenance and preferred source. Provide clean installable plugin ZIP separately from the requirements kit only when it passes release gates ([delivery/release.md](./delivery/release.md)).

Builder Queue routing: [tasks/doge-pay-story-execution-pipeline.md](./tasks/doge-pay-story-execution-pipeline.md). Do not materialize STORY/pkg or scaffold PHP without OP authorship / implement wave.
