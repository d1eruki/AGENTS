# Репозиторий инструкций для агентов

Глобальная инструкция задаёт обязательный порядок работы и направляет к тематическим маршрутизаторам. Те открывают только нужные для задачи инструкции и справочные материалы.

## Подключение

Весь репозиторий подключается как `~/.codex/agent-guidance`, а [`global.md`](./global.md) — как `~/.codex/AGENTS.md`. Codex загружает глобальную инструкцию в каждой задаче. Остальные файлы читаются по переходам из неё и тематических маршрутизаторов, а не автоматически по именам.

## Иерархия

Правила распределены по трём уровням. [Руководство по ведению инструкций](guidance/index.md) объясняет, куда добавлять требования и как проверять переносы.

```text
global.md                         — общие правила и выбор тем
<тема>/index.md                   — требования области и выбор справочников
<тема>/references/<операция>.md   — правила конкретной операции
```

Каждый тематический каталог содержит один `index.md` — точку входа с переходами по задачам. Отдельные инструкции и материалы лежат в `references/` и читаются только при необходимости; вложенные каталоги ради одного `index.md` не нужны.

Для [откликов на вакансии](./job-application/index.md) положи своё резюме в `~/.codex/job-application/resume.pdf` в своей домашней папке. Резюме, приложенное к конкретному отклику, имеет приоритет.

## Каталог инструкций

| Инструкция                                                                                                           | Назначение                                                                                        |
| -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| [`global.md`](./global.md)                                                                                           | Общие правила, план перед правками, маршрутизация и поддержание документации.                     |
| [`guidance/index.md`](./guidance/index.md)                                                                           | Ведение инструкций.                                                                               |
| [`guidance/references/synchronization.md`](./guidance/references/synchronization.md)                                 | Синхронизация глобальных ссылок.                                                                  |
| [`orchestration/index.md`](./orchestration/index.md)                                                                 | Координация субагентов.                                                                           |
| [`git/index.md`](./git/index.md)                                                                                     | Работа с Git.                                                                                     |
| [`project-setup/index.md`](./project-setup/index.md)                                                                 | Git, структура каталогов, именование и хранение ресурсов.                                         |
| [`project-setup/references/fonts.md`](./project-setup/references/fonts.md)                                           | Собственные шрифты, сборка, выпуск и подключение к сайту.                                         |
| [`project-setup/references/readme.md`](./project-setup/references/readme.md)                                         | Содержание README.md.                                                                             |
| [`versioning/index.md`](./versioning/index.md)                                                                       | Версии проектов.                                                                                  |
| [`publishing/index.md`](./publishing/index.md)                                                                       | Выпуск пакетов и подпись приложений.                                                              |
| [`publishing/references/app-signing.md`](./publishing/references/app-signing.md)                                     | Подпись приложений и имя издателя.                                                                |
| [`publishing/references/npm.md`](./publishing/references/npm.md)                                                     | Выпуск npm-пакетов.                                                                               |
| [`development/index.md`](./development/index.md)                                                                     | Выбор правил анализа и изменения кода.                                                            |
| [`development/references/analysis.md`](./development/references/analysis.md)                                         | Прямые и обратные связи, границы изменений.                                                       |
| [`development/references/api.md`](./development/references/api.md)                                                   | Контракты API, повторы и конфликты запросов.                                                      |
| [`development/references/migrations.md`](./development/references/migrations.md)                                     | Совместимость версий, перенос данных и откат.                                                     |
| [`development/references/observability.md`](./development/references/observability.md)                               | Журналы, метрики и оповещения.                                                                    |
| [`development/references/review.md`](./development/references/review.md)                                             | Проверка замечаний и оценка последствий.                                                          |
| [`diagnostics/index.md`](./diagnostics/index.md)                                                                     | Выбор этапов диагностики неисправностей в приложениях, системе, сети и оборудовании.              |
| [`diagnostics/references/experiments.md`](./diagnostics/references/experiments.md)                                   | Минимальные тесты, безопасные исправления, откат и условия остановки.                             |
| [`diagnostics/references/investigation.md`](./diagnostics/references/investigation.md)                               | Симптомы, исходное состояние, логи и проверяемые гипотезы.                                        |
| [`diagnostics/references/reporting.md`](./diagnostics/references/reporting.md)                                       | Промежуточные и итоговые диагностические отчёты.                                                  |
| [`frontend/index.md`](./frontend/index.md)                                                                           | Выбор ветки по задаче и стеку фронтенда.                                                          |
| [`frontend/references/3d-scenes.md`](./frontend/references/3d-scenes.md)                                             | Масштаб моделей, владение 3D-сценой, оптика, диагностика артефактов и производительность рендера. |
| [`frontend/references/transparent-materials.md`](./frontend/references/transparent-materials.md)                     | Прозрачные материалы, сосуды, жидкости и проверка преломления.                                    |
| [`frontend/references/accessibility.md`](./frontend/references/accessibility.md)                                     | Клавиатура, фокус, контраст и локализация.                                                        |
| [`frontend/references/animations.md`](./frontend/references/animations.md)                                           | Анимации и эффекты.                                                                               |
| [`frontend/references/architecture.md`](./frontend/references/architecture.md)                                       | Состояние, жизненный цикл и диагностика интерфейса.                                               |
| [`frontend/references/assets.md`](./frontend/references/assets.md)                                                   | Ресурсы фронтенда.                                                                                |
| [`frontend/references/colors.md`](./frontend/references/colors.md)                                                   | Цвета и темы интерфейса.                                                                          |
| [`frontend/references/dependencies-and-tooling.md`](./frontend/references/dependencies-and-tooling.md)               | Совместимое обновление среды, зависимостей и инструментов.                                        |
| [`frontend/references/deployment.md`](./frontend/references/deployment.md)                                           | Аудит после публикации.                                                                           |
| [`frontend/references/foundations.md`](./frontend/references/foundations.md)                                         | Основы работы с интерфейсом.                                                                      |
| [`frontend/references/layout.md`](./frontend/references/layout.md)                                                   | Компоновка и адаптивность.                                                                        |
| [`frontend/references/navigation.md`](./frontend/references/navigation.md)                                           | Ссылки и страницы ошибок.                                                                         |
| [`frontend/references/performance.md`](./frontend/references/performance.md)                                         | Производительность фронтенда.                                                                     |
| [`frontend/references/security.md`](./frontend/references/security.md)                                               | Безопасность веб-проектов и разграничение доступа.                                                |
| [`frontend/references/tailwind.md`](./frontend/references/tailwind.md)                                               | Оформление с Tailwind CSS, токенами и вариантами.                                                 |
| [`frontend/references/testing.md`](./frontend/references/testing.md)                                                 | Выбор проверок, изоляция сценариев и сетевые ошибки.                                              |
| [`frontend/references/typography.md`](./frontend/references/typography.md)                                           | Типографика интерфейса.                                                                           |
| [`frontend/references/vue.md`](./frontend/references/vue.md)                                                         | Компоненты Vue, реактивность и владение состоянием.                                               |
| [`skills/content-manifest/SKILL.md`](./skills/content-manifest/SKILL.md)                                             | Интеграция с общей админкой content-manifest, редактирование и публикация контента.               |
| [`figma/index.md`](./figma/index.md)                                                                                 | Выбор ветки по виду работы в Figma.                                                               |
| [`figma/references/components.md`](./figma/references/components.md)                                                 | Создание и изменение компонентов, проверка связей и зависимостей.                                 |
| [`figma/references/design-system-foundations.md`](./figma/references/design-system-foundations.md)                   | Геометрия и основы дизайн-системы.                                                                |
| [`figma/references/design-system-quality.md`](./figma/references/design-system-quality.md)                           | Организация, коммуникация и проверка.                                                             |
| [`figma/references/design-system-rollout.md`](./figma/references/design-system-rollout.md)                           | Пробное внедрение и массовая замена.                                                              |
| [`figma/references/design-system-workflow.md`](./figma/references/design-system-workflow.md)                         | Рабочий процесс дизайн-системы.                                                                   |
| [`figma/references/design-reference.md`](./figma/references/design-reference.md)                                     | Работа по образцу и визуальная проверка соответствия.                                             |
| [`figma/references/design-system.md`](./figma/references/design-system.md)                                           | Аудит, рефакторинг и внедрение дизайн-системы; переходы к подробным справочникам.                 |
| [`figma/references/design-to-code-architecture.md`](./figma/references/design-to-code-architecture.md)               | Устройство генератора Figma → код, формат IR и этапы его разработки.                              |
| [`figma/references/design-to-code-compiler.md`](./figma/references/design-to-code-compiler.md)                       | Детерминированная генерация HTML/CSS из данных Figma и числовая проверка.                         |
| [`figma/references/design-to-code-sections.md`](./figma/references/design-to-code-sections.md)                       | Перенос существующей страницы Figma в код по секциям.                                             |
| [`figma/references/foundations.md`](./figma/references/foundations.md)                                               | Общие правила для всех работ в Figma.                                                             |
| [`figma/references/layout-api.md`](./figma/references/layout-api.md)                                                 | Структура макета Figma — заметки об API.                                                          |
| [`figma/references/layout-basics.md`](./figma/references/layout-basics.md)                                           | Общие правила компоновки элементов Figma и сохранения ручных правок.                              |
| [`figma/references/layout-grid.md`](./figma/references/layout-grid.md)                                               | Сетки Auto Layout, расчёт колонок, размещение и проверка карточек.                                |
| [`figma/references/layout-structure.md`](./figma/references/layout-structure.md)                                     | Страницы Figma на сетке с переменными; API-нюансы в соседнем справочнике.                         |
| [`figma/references/spacing.md`](./figma/references/spacing.md)                                                       | Измерение отступов, адаптация и расчёт сетки.                                                     |
| [`figma/references/typography.md`](./figma/references/typography.md)                                                 | Язык, переносы, типографическая шкала, размеры и структура текстовых узлов.                       |
| [`figma/references/variables.md`](./figma/references/variables.md)                                                   | Коллекции, режимы и проверка привязок.                                                            |
| [`figma/references/wireframes.md`](./figma/references/wireframes.md)                                                 | Вайрфреймы, базовые настройки и рекомендации для лендингов.                                       |
| [`macos/index.md`](./macos/index.md)                                                                                 | Интерфейсы macOS, проверочная сборка, подготовка к распространению и установка.                   |
| [`macos/references/accessibility-localization-privacy.md`](./macos/references/accessibility-localization-privacy.md) | Доступность, локализация и приватность.                                                           |
| [`macos/references/commands-and-input.md`](./macos/references/commands-and-input.md)                                 | Команды и ввод.                                                                                   |
| [`macos/references/components.md`](./macos/references/components.md)                                                 | Компоненты.                                                                                       |
| [`macos/references/implementation.md`](./macos/references/implementation.md)                                         | Рекомендации по реализации.                                                                       |
| [`macos/references/macos-foundations.md`](./macos/references/macos-foundations.md)                                   | Основы macOS.                                                                                     |
| [`macos/references/patterns-and-workflows.md`](./macos/references/patterns-and-workflows.md)                         | Паттерны и сценарии работы.                                                                       |
| [`macos/references/review-checklist.md`](./macos/references/review-checklist.md)                                     | Контрольный список проверки по macOS HIG.                                                         |
| [`macos/references/system-integrations.md`](./macos/references/system-integrations.md)                               | Системные интеграции.                                                                             |
| [`macos/references/visual-foundations.md`](./macos/references/visual-foundations.md)                                 | Визуальные основы.                                                                                |
| [`macos/references/windows-and-layout.md`](./macos/references/windows-and-layout.md)                                 | Окна и компоновка.                                                                                |
| [`3d-modeling/index.md`](./3d-modeling/index.md)                                                                     | Выбор инструкций для моделирования, браузерной интеграции и рендеров.                             |
| [`3d-modeling/references/reference-modeling.md`](./3d-modeling/references/reference-modeling.md)                     | Построение формы по референсам, топология, сверка ракурсов и подготовка результата к показу.      |
| [`image-generation/index.md`](./image-generation/index.md)                                                           | Создание, редактирование, замена и подключение изображений и рендеров.                            |
| [`project-documents/index.md`](./project-documents/index.md)                                                         | Выбор правил для содержания проектных документов и оценок работ.                                  |
| [`project-documents/references/content.md`](./project-documents/references/content.md)                               | Границы содержания документа и разделение фактов, требований и планов.                            |
| [`project-documents/references/estimates.md`](./project-documents/references/estimates.md)                           | Оценка сроков и стоимости по подтверждённому объёму работ.                                        |
| [`job-application/index.md`](./job-application/index.md)                                                             | Персонализированные отклики на вакансии по резюме.                                                |
| [`job-application/references/writing-guide.md`](./job-application/references/writing-guide.md)                       | Руководство по написанию сопроводительного письма.                                                |
| [`hosting/index.md`](./hosting/index.md)                                                                             | Выбор правил для развёртывания сайта, DNS, почты и HTTPS.                                         |
| [`hosting/references/mail.md`](./hosting/references/mail.md)                                                         | Доменная почта и проверка доставки при миграции.                                                  |
| [`hosting/references/deployment.md`](./hosting/references/deployment.md)                                             | Подготовка, развёртывание сайта и проверка миграции на хостинг.                                   |
