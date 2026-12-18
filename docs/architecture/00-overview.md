# Architecture overview — doge-pay (thin)

**Updated:** `2026-12-18T11:58:18Z`  
**Status:** Draft · thin pointer (U5: no full interview this wave)  
**Canonical REQ:** [../requirements/02-architecture.md](../requirements/02-architecture.md)  
**Inbound detail:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/02-architecture.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/requirements/02-architecture.md)

## Verified as-is

| Seam | Fact |
|------|------|
| Plugin PHP / tables / REST | **Absent** — empty `doge-pay/` tree beyond docs + nested `.git` |
| WooCommerce gateway | **Absent** |
| Chain adapters | **Absent** |

## Target shape (from kit — proposed names)

Woo Classic/Blocks/order-pay → authorized REST → intent + quote → DB; Action Scheduler → adapters → independent verifier → evidence claims → idempotent Woo outbox. Frontend never settles payment.

Entities: `route_config`, `intent`, `quote`, `evidence`, `evidence_claim`, `journal`, `outbox`, `scan_cursor` — see REQ-02.

**Next (optional OP):** Architect `target-tech-architecture` / interview before PAY-02 implement.
