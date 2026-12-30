# FTR-PM-CAP-001 — Контракт реестра возможностей FATHER
Версия 0.2 | 30.12.2026 | PROPOSED | Владелец: ViktorKVS | Квалификация: NOT_PERFORMED

<!-- FATHER-NAV:BEGIN -->
**Навигация:** [Главная](../../README.md) → [Альбом документации](../README.md) → [04. Контракты документов](README.md) → Контракт реестра возможностей FATHER

← [Каталог Presales](PRESALES_DOCUMENTS.md) · [Источники](../research/SOURCES.md) →
<!-- FATHER-NAV:END -->

**PM-R08 — сквозная цель:** преобразовать требования заказчика в доказательную матрицу соответствия проверенным возможностям FATHER и подготовить согласованное технически реализуемое, экономически обоснованное коммерческое предложение (КП). Не обещать непроверенную готовность; остаточные разрывы, стоимость, сроки, риски и условия явно отражать.

Реестр — источник фактов о возможностях, не список маркетинговых обещаний. Здесь определён контракт, а не заполненный реестр реальных продуктов. Для каждого элемента: capability_id, name, category, owner, version, repo_ref, scope, interface_contract, limitations, maturity, qualification_status, qualified_scope, evidence_ref, evidence_date, expiry/review_condition, dependencies, license, adaptation_estimate, operation_cost, resource_availability, data_classification, access_policy, update_timestamp. Значения UNKNOWN/TBD с ответственным, условиями закрытия и датой проверки. Запись обязана иметь источник и версию; отсутствующий факт не заменяется оценкой.

Пример синтетической записи для проверки схемы: CAP-DEMO-001, версия demo, статус NOT_QUALIFIED, evidence отсутствует; по требованию заказчика классификация UNKNOWN или DEVELOP, но не READY. Реальные ALINA, SCHOOL, POLYGON и другие проекты требуют отдельной инвентаризации, проверки evidence и области применимости.

## Контроль
Матрица many-to-many req ↔ capability проверяет обязательность, ограничения, версию, scope, доказательство, незакрытый GAP и стоимость. Владелец реестра подтверждает обновление, POLYGON измеряет, ZERO контролирует измерения. Product Manager использует разрешённый снимок и формирует запрос на уточнение, не изменяет статус квалификации самостоятельно. [Presales](PRESALES_DOCUMENTS.md) · [Контур](../architecture/PRESALES_FLOW.md) · [Испытания](../assurance/TEST_PLAN.md)

---
[Главная](../../README.md) · [Альбом документации](../README.md)
