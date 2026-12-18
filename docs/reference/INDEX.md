# Reference — doge-pay

**Updated:** `2026-12-18T13:14:18Z`  
**Policy:** Engineering reuse boundaries and provenance text live in project canon. ZIP and CSV remain **pointer-to-inbound** (do not install upstream on production for inspection).

## Canon text

| Artifact | Project path |
|----------|--------------|
| Selective reuse map / gaps / procedure | [`reuse-boundaries.md`](./reuse-boundaries.md) |
| Upstream provenance + licensing gate | [`provenance.md`](./provenance.md) |

## Binary / inventory pointers (inbound)

| Artifact | Inbound path |
|----------|--------------|
| Upstream ZIP CryptoPay Lite 2.4.2 | [`…/reference/cryptopay-wc-lite-2.4.2.zip`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/reference/cryptopay-wc-lite-2.4.2.zip) |
| Composer deps CSV | [`…/reference/composer-dependencies.csv`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/reference/composer-dependencies.csv) |

**Owner:** PAY-01 · REQ-05. Extract locally; file-level reuse ledger; no copy of upstream marks/opaque frontend without rights. Key engineering constraints (float replacement, event-level claims, durable reservations, exclude vendor telemetry) are in [`reuse-boundaries.md`](./reuse-boundaries.md) and are mandatory PAY-01 inputs.
