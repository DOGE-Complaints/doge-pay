# QA matrix — doge-pay (project SSOT)

**Updated:** `2026-12-18T11:58:18Z`  
**Traces inbound:** [`../../../docs/inbound for requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/qa.md`](../../../docs/inbound%20for%20requirements/DOGEstonia-Pay-Development-Kit-v1.0/delivery/qa.md)

Full scenario table Q01–Q25 lives in inbound. Project rule: **no results preclaimed**. Plugin Absent → all Q* = not run.

| Band | IDs | Owner REQ / task |
|------|-----|------------------|
| Install / Woo | Q01–Q02 | REQ-01 · PAY-02/03 |
| Routes | Q03–Q04 | REQ-01 · REQ-03 · PAY-04/09 |
| Quote / match | Q05–Q09 | REQ-03 · PAY-05… |
| Chain evidence | Q10–Q17 | REQ-03 · REQ-05 · PAY-06…12 |
| Merchant / UX | Q18–Q20 | REQ-04 · REQ-01 · PAY-10/11 |
| Security / release | Q21–Q25 | REQ-05 · PAY-12/13 |

**Release acceptance (kit):** Q01–24 PASS with artifacts; Q25 disabled-state PASS / live LOVE BLOCKED intentionally.
