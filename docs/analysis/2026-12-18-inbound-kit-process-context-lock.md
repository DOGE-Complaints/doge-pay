# Context lock — doge-pay inbound kit process

**UTC:** `2026-12-18T11:58:18Z`  
**Plan:** [`.cursor/plans/doge-pay_inbound_kit_process.plan.md`](../../../.cursor/plans/doge-pay_inbound_kit_process.plan.md)  
**Inbound (read-only):** [`docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/)  
**Profile:** `doge-pay` · focus `doge-pay/`  
**Rules:** [`.cursor/rules/analysis.mdc`](../../../.cursor/rules/analysis.mdc)

## Role / goal

Супервизор Zeya888: kit → канон docs/REQ в проекте; оригинал inbound не править; без invent plugin PHP; STORY только после proposal+OP approve.

## Out of scope (this process wave)

- Plugin `.php` / composer product / upstream ZIP on prod
- Invent `STORY-DOGEPAY-*` / product pkg without approve
- Commit/push without OP
- Mutating inbound kit files

## Unknown locks (U1–U7) — closed for this wave

| ID | Lock |
|----|------|
| U1 | Target tree: `docs/{requirements,architecture,analysis,delivery,ux,reference}/` + `docs/PROVENANCE.md` + `docs/DECISIONS.md` + `docs/README.md`; keep existing `docs/tasks/` |
| U2 | **Pointer-to-inbound** for binaries (PNG/webp/zip); project-side INDEX/README only — no binary copy into nested `doge-pay/.git` |
| U3 | **Hybrid:** REQ-01…05 1:1 kit requirements; PAY-01…13 covered via `delivery/roadmap.md` + coverage matrix (not 13 REQs) |
| U4 | Project SSOT roadmap: `doge-pay/docs/delivery/roadmap.md` (traces inbound; inbound unchanged) |
| U5 | **Thin** architecture overview only (no full interview wave) |
| U6 | Backlog: **proposal + coverage matrix** only; no STORY materialize |
| U7 | Method prompt under `prompts/architect/`; Work surface via dialog-restore catalog + prompts-manual Frequent |

## Non-negotiables (from kit AGENTS)

Merchant custody only; server-authoritative quotes; no invent $LOVE/mainnet facts; Soft≠Live; name ≠ create.
