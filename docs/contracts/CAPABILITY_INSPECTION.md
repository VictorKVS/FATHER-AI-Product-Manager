# FTR-PM-CAP-INSP-001 — Первичная инспекция возможностей FATHER
Версия 0.1 | 30.12.2026 | DRAFT | NOT_QUALIFIED

<!-- FATHER-NAV:BEGIN -->
**Навигация:** [Главная](../../README.md) → [Альбом документации](../README.md) → [04. Контракты документов](README.md) → Инспекция возможностей

← [Контракт реестра](CAPABILITY_REGISTRY.md) · [Атомарный реестр](CAPABILITY_ATOMIC.md) →
<!-- FATHER-NAV:END -->

## Принцип открытого мира
Реестр — наблюдаемый снимок, не граница допустимых предложений. Для требования, не покрытого текущим портфелем, агент исследует внешние библиотеки/сервисы, покупку, партнёрское исполнение, собственное исследование и новую разработку; сравнивает варианты по срокам, цене, лицензиям, ИБ, ресурсам и квалификации. Отсутствие записи = UNKNOWN, а не UNSUPPORTED. Запреты закона, безопасности и полномочий сохраняются. Никакой внешний компонент не считается READY без проверки и допустимого использования.

## Метод и границы
Поиск доступных репозиториев GitHub по FATHER/ALINA/POLYGON/OSINT/SECGRAPH/UAG; прочитаны README и отдельные документы, выполнены точечные просмотры каталогов. Ни один исходный репозиторий не изменён. Снимок выборочный, не полная инвентаризация всех веток, хранилищ или специалистов. В открытом документе приведены только публичные проекты; частные данные и закрытые репозитории не публикуются. Статусы ниже характеризуют обнаруженное evidence, не квалификацию поставки; фиксируем blob SHA прочитанного документа, не SHA коммита. Запуски и повторная квалификация не выполнялись.

| ID | Источник | Потенциальная возможность | Уровень наблюдения | Доказательство / ограничение | Blob SHA |
|---|---|---|---|---|---|
| CAP-CAND-001 | [alina-knowledge-worker](https://github.com/VictorKVS/alina-knowledge-worker/blob/main/docs/research/ALINA_M1_DEFENSE_RU.md) | Извлечение и структурирование знаний; ограниченный M1 | DEMO_EVIDENCE | M1 14/14 синтетика; CMP04 15/15; квалификация NOT_PERFORMED; отчет M1. | ad97e88346e59c7e7e72501cc2aa7321bebc56ef |
| CAP-CAND-002 | [ALINA-OTUS-AI-ARCHITECT-2026](https://github.com/VictorKVS/ALINA-OTUS-AI-ARCHITECT-2026/blob/main/README.md) | Архитектурный альбом и демонстрация корпоративных знаний | DEMO_DOCUMENTED | README разделяет M1/Studio/FULL; целевая промышленная архитектура не доказана. | fbbf79fd488e34cb77531d2093193f10bc050d16 |
| CAP-CAND-003 | [OSINT_deepseek](https://github.com/VictorKVS/OSINT_deepseek/blob/main/README.md) | Поиск и исследования, аналитические отчёты, коммерческая разведка | CODE_AND_DESIGN_OBSERVED | README, каталоги кода и тестов присутствуют; конкретные сценарии и результаты ещё сверить. | 5783d85afa832e9f22bcf16f6f5e7472f0d06373 |
| CAP-CAND-004 | [OSINT_TRICOLOR](https://github.com/VictorKVS/OSINT_TRICOLOR/blob/main/PROJECT_STATUS_HOLD.md) | Офлайн-приём и нормализация находок, отчётность | HOLD_EXPERIMENTAL | Офлайн MVP экспериментален; статус HOLD, возобновление по условиям проекта. | 7113f5f55ea75df72cb5f3f94425ed258266ecb4 |
| CAP-CAND-005 | [MVP](https://github.com/VictorKVS/MVP/blob/main/README.md) | Шлюз безопасных действий агентов UAG | CODE_AND_TESTS_OBSERVED | README, src и каталог тестов обнаружены; успешность, версии, scope и лицензии не проверены. | 396eafbdc71ba24810d457d7cd1ad1a813c67e7e |
| CAP-CAND-006 | [SecGraph](https://github.com/VictorKVS/SecGraph/blob/main/README.md) | Графовая база знаний и аудит ИБ | DESIGN_OBSERVED | README и roadmap; backend-каталог обнаружен, работоспособность не подтверждена. | f75f30a2f2ce45ee54d56a1fd9a07f12550bc0db |
| CAP-CAND-007 | [mindforge-polygon-framework](https://github.com/VictorKVS/mindforge-polygon-framework) | Испытания агентов и инженерные основы полигона | DOC_TREE_OBSERVED | Корневого README не найдено; каталоги DOCS и docs обнаружены, требуется чтение паспортов и evidence. | TBD |
| CAP-CAND-008 | [FATHER-AI-AGENT-SCHOOL](https://github.com/VictorKVS/FATHER-AI-AGENT-SCHOOL/blob/main/README.md) | Подготовка, корректировка и профессиональная квалификация агентов | IDEA_PROPOSED | README: IDEA/PROPOSED/NOT_QUALIFIED; целевые интеграции. | 9309cd73224b951282e03151c06dfe66bca65f53 |
| CAP-CAND-009 | [FATHER-Business-Analyst-Agent](https://github.com/VictorKVS/FATHER-Business-Analyst-Agent/blob/main/README.md) | Бизнес-анализ требований, процессы и документы | DESIGN_PROPOSED | README: NOT_PERFORMED; реализация отсутствует. | af7b727e0d9cf8842b0c76c150117b77603b6486 |
| CAP-CAND-010 | [FATHER-AI-Product-Manager](https://github.com/VictorKVS/FATHER-AI-Product-Manager/blob/main/README.md) | Presales, GAP-анализ и коммерческие предложения | DESIGN_DRAFT | README: DRAFT/NOT_PERFORMED; реализация не выполнена. | e7ffb22fb33c0589fffd2013278e49f0a94d9838 |
| CAP-CAND-011 | [FATHER-Agent-Reference-Architecture](https://github.com/VictorKVS/FATHER-Agent-Reference-Architecture/blob/main/README.md) | Типовые проекты профессиональных агентов, классы, AP/SEC | DESIGN_PROPOSED | README: PROPOSED; первый MVP задуман как виртуальный контроль освещения. | aabaabd606480c09e8a6f2c16ba2fae225723de9 |
| CAP-CAND-012 | [FATHER_CODEX](https://github.com/VictorKVS/FATHER_CODEX/blob/main/README.md) | Программная инженерия и проверяемые артефакты | BOOTSTRAP | README: bootstrap/architecture definition; не подтверждает работающий автономный агент. | f34b82b18123542980184da7810c9ce222776c4d |
| CAP-CAND-013 | [FATHER-Universal-AI-Engine](https://github.com/VictorKVS/FATHER-Universal-AI-Engine/blob/main/docs/03_REQUIREMENTS_AND_ACCEPTANCE.md) | Адаптеры моделей, промпты, RAG, orchestration | DOCUMENTED_REQUIREMENTS | Требования FR/NFR/AT прочитаны; нет подтверждения выполнения AT. | 8733bd6fcd41011cbd9f7c33cb071997cc43b281 |
| CAP-CAND-014 | [FATHER-Engineering-Competency-Lab](https://github.com/VictorKVS/FATHER-Engineering-Competency-Lab/blob/main/README.md) | Инженерная подготовка и тестирование компетенций | PRE_EXPERIMENT | README: CURRICULUM DESIGN / PRE-EXPERIMENT. | 4fc899715c2e870a8fc1d0227997213f413721bb |
| CAP-CAND-015 | [FATHER-Automation-Control-Center](https://github.com/VictorKVS/FATHER-Automation-Control-Center/blob/main/README.md) | Реестры автоматизаций, расчёт загрузки | DOCUMENTED_TOOLING | README описывает команды и артефакты; запуск и текущие результаты не проверены. | 121594f6579ec42b0d9f0cb4bd49ac8c4221d9cb |
| CAP-CAND-016 | [father-media-lab](https://github.com/VictorKVS/father-media-lab/blob/main/README.md) | Креативная фабрика, изображения и видеопроизводство | L0_INVENTORY | README: L0, первый технический этап предстоит; видео не доказано. | d788fcc7b18eb336f635097c9821f49721433dda |
| CAP-CAND-017 | [OSINT_Python_Go_Security_Automation](https://github.com/VictorKVS/OSINT_Python_Go_Security_Automation) | Потенциальная ветка OSINT и автоматизации ИБ | EMPTY_REPOSITORY | API сообщает пустой репозиторий; функциональность не доказана. | TBD |

## Следующие работы по каждой записи
1. Выделить атомарные возможности и соответствующие бизнес-сценарии, отделить родственные демонстрации от самостоятельных реализаций.
2. Зафиксировать точный commit, контракт, версию, лицензию, зависимости, тестовую среду, протокол и фактическую доступность ресурсов.
3. Проверить реализацию и испытания на ограниченном сценарии; при необходимости POLYGON и ZERO; согласовать границы повторного использования.
4. Определить цену/трудоёмкость/сроки и владельца, проверить актуальность при каждом КП.
5. При пробеле создать исследовательское задание PRE-D04/PRE-D07 и оценить альтернативы до решения владельца. Подтверждённое READY присваивается только конкретной паре requirement ↔ capability в доказанной области, не всему репозиторию.

Все 17 записей являются кандидатами. Готовность к поставке не оценивалась, поэтому READY не присвоен. Следующее: приоритетная детальная инспекция кандидатов ALINA, OSINT, UAG и POLYGON, затем остальных, плюс постоянный поиск новых решений.

[Контур Presales](../architecture/PRESALES_FLOW.md) · [План испытаний](../assurance/TEST_PLAN.md)


## Итерация 1 — углубление
[24 атомарные карточки](CAPABILITY_ATOMIC.md) четырёх приоритетных кандидатов с фиксированными commit/blob SHA; CSV и Markdown. UAG и POLYGON содержат блокирующие ограничения, ALINA/OSINT — исторические evidence и тестовые контракты. Не присвоено READY.

---
[Главная](../../README.md) · [Альбом документации](../README.md)
