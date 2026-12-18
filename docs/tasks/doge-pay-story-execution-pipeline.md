# Doge-Pay — Story execution pipeline

> **Профиль Builder Queue:** `doge-pay`  
> **Операторский маршрут:** [`docs/methodology/Zeya888-builder-queue/core/workflow.md`](../../../docs/methodology/Zeya888-builder-queue/core/workflow.md)  
> **Runtime plan:** [`.cursor/plans/Doge-Pay_builder.plan.md`](../../../.cursor/plans/Doge-Pay_builder.plan.md)

## SSOT

| Слой | Источник |
|------|----------|
| **Implementation agent contract** | [`../IMPLEMENTATION-CONTRACT.md`](../IMPLEMENTATION-CONTRACT.md) — **обязателен** до PAY / PHP / P3 |
| Builder Queue statuses | [`bullrun-launch-index.md`](bullrun-launch-index.md) |
| Очередь исполнения | immutable `doge-pay-active-packages/pkg-*.yaml` |
| Backlog | [`backlog-stories/INDEX.md`](backlog-stories/INDEX.md) |
| Requirements | [`../requirements/INDEX.md`](../requirements/INDEX.md) |
| Dashboard | [`doge-pay-mvp-dashboard.md`](doge-pay-mvp-dashboard.md) |
| Roadmap | [`../delivery/roadmap.md`](../delivery/roadmap.md) |
| Operator contract | [`doge-pay-operator-contract.md`](../../../docs/methodology/Zeya888-builder-queue/contracts/doge-pay-operator-contract.md) |
| Tests | `cd doge-pay && php -v` (`profiles.yaml` → `test_command`) |

## Skill routing

| Зона | Skill |
|------|-------|
| WordPress plugin (PHP) | `wordpress-pro` |
| PHP fallback | `php-pro` |
| Task README override | as declared in README |

## Boundary

Focus `doge-pay/` only. Nested `.git` ≠ root DOGEstonia. Do not invent plugin PHP / product stories without OP authorship.

## Перед batch-run / перед PHP (обязательно)

0. Прочитать [`../IMPLEMENTATION-CONTRACT.md`](../IMPLEMENTATION-CONTRACT.md) (kit AGENTS canon: no real payments in test, one slice, stop on license/tokenomics/custody, report UX deviations, symbol map before reuse).
1. [`bullrun-launch-index.md`](bullrun-launch-index.md) §«Актуальная точка».
2. [`doge-pay-active-package.current.yaml`](doge-pay-active-package.current.yaml) → `package_file`.
3. `python3 docs/methodology/Zeya888-builder-queue/cli/builder_resolve_queue.py --project doge-pay --verify`
4. Epic/story without materialized task queue → **P1.1** / **P1.3**, not P3 Execute.
5. One `input_mode` per session (operator contract §4).

## Gate: Story AC

After last task README in story — AC from materialized story or backlog `STORY-DOGEPAY-*`.

## Gate: Epic AC

After all stories in epic — Epic AC from `EPIC-DOGEPAY-*` when Present.
