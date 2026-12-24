# Репозиторий инструкций для агентов

Глобальная инструкция задаёт обязательный порядок работы и направляет к тематическим маршрутизаторам. Те открывают только нужные для задачи инструкции и справочные материалы.

## Подключение

Весь репозиторий подключается как `~/.codex/agent-guidance`, а [`global.md`](./global.md) — как `~/.codex/AGENTS.md`. Codex загружает глобальную инструкцию в каждой задаче. Остальные файлы читаются по переходам из неё и тематических маршрутизаторов, а не автоматически по именам.

## Иерархия

```text
.
├── global.md
├── project-setup/
│   └── index.md
├── 3d-modeling/
│   ├── index.md
│   └── references/
│       └── reference-modeling.md
├── image-generation/
│   └── index.md
├── diagnostics/
│   ├── index.md
│   └── references/
│       ├── investigation.md
│       ├── experiments.md
│       └── reporting.md
├── frontend/
│   ├── index.md
│   └── references/
│       ├── engineering.md
│       ├── 3d-scenes.md
│       ├── maintenance.md
│       ├── verification.md
│       ├── tailwind.md
│       └── vue.md
├── project-documents/
│   ├── index.md
│   └── references/
│       ├── content.md
│       └── estimates.md
├── figma/
│   ├── index.md
│   └── references/
│       ├── design-system.md
│       ├── design-system-discovery.md
│       ├── design-system-rollout.md
│       ├── design-system-components.md
│       ├── design-system-foundations.md
│       ├── design-system-quality.md
│       ├── typography.md
│       ├── variables.md
│       ├── spacing.md
│       ├── layout-basics.md
│       ├── layout-structure.md
│       ├── layout-api.md
│       ├── design-to-code-sections.md
│       ├── design-to-code-compiler.md
│       ├── design-to-code-architecture.md
│       ├── wireframes.md
│       ├── wireframes-style.md
│       ├── wireframes-grid.md
│       ├── wireframes-sizing.md
│       ├── wireframes-text.md
│       └── wireframes-components.md
├── macos/
│   ├── index.md
│   └── references/
├── timeweb/
│   ├── index.md
│   └── references/
└── job-application/
    ├── index.md
    └── references/
```

Каждый тематический каталог содержит один `index.md` — точку входа с переходами по задачам. Отдельные инструкции и материалы лежат в `references/` и читаются только при необходимости; вложенные каталоги ради одного `index.md` не нужны.

Для [откликов на вакансии](./job-application/index.md) положи своё резюме в `~/.codex/job-application/resume.pdf` в своей домашней папке. Резюме, приложенное к конкретному отклику, имеет приоритет.

## Каталог инструкций

| Инструкция                                                                                             | Назначение                                                                                        |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| [`global.md`](./global.md)                                                                             | Общие правила, план перед правками, маршрутизация и поддержание документации.                     |
| [`project-setup/index.md`](./project-setup/index.md)                                                  | Git, структура каталогов, именование и хранение ресурсов.                                       |
| [`3d-modeling/index.md`](./3d-modeling/index.md)                                                       | Выбор инструкций для моделирования, браузерной интеграции и рендеров.                             |
| [`3d-modeling/references/reference-modeling.md`](./3d-modeling/references/reference-modeling.md)       | Построение формы по референсам, топология, сверка ракурсов и подготовка результата к показу.      |
| [`image-generation/index.md`](./image-generation/index.md)                                             | Сохранение пропорций и границ содержимого, отсутствие свечения на прозрачных изображениях.        |
| [`diagnostics/index.md`](./diagnostics/index.md)                                                       | Выбор этапов диагностики неисправностей в приложениях, системе, сети и оборудовании.              |
| [`diagnostics/references/investigation.md`](./diagnostics/references/investigation.md)                 | Симптомы, исходное состояние, логи и проверяемые гипотезы.                                        |
| [`diagnostics/references/experiments.md`](./diagnostics/references/experiments.md)                     | Минимальные тесты, безопасные исправления, откат и условия остановки.                             |
| [`diagnostics/references/reporting.md`](./diagnostics/references/reporting.md)                         | Промежуточные и итоговые диагностические отчёты.                                                  |
| [`frontend/index.md`](./frontend/index.md)                                                             | Выбор ветки по задаче и стеку фронтенда.                                                          |
| [`frontend/references/engineering.md`](./frontend/references/engineering.md)                           | Сквозная архитектура и диагностика интерфейса.                                                    |
| [`frontend/references/3d-scenes.md`](./frontend/references/3d-scenes.md)                               | Масштаб моделей, владение 3D-сценой, оптика, диагностика артефактов и производительность рендера. |
| [`frontend/references/maintenance.md`](./frontend/references/maintenance.md)                           | Совместимое обновление среды, зависимостей и инструментов.                                        |
| [`frontend/references/verification.md`](./frontend/references/verification.md)                         | Устойчивые тесты и соразмерная проверка изменений.                                                |
| [`frontend/references/tailwind.md`](./frontend/references/tailwind.md)                                 | Оформление с Tailwind CSS, токенами и вариантами.                                                 |
| [`frontend/references/vue.md`](./frontend/references/vue.md)                                           | Компоненты Vue, реактивность и владение состоянием.                                               |
| [`project-documents/index.md`](./project-documents/index.md)                                           | Выбор правил для содержания проектных документов и оценок работ.                                  |
| [`project-documents/references/content.md`](./project-documents/references/content.md)                 | Границы содержания документа и разделение фактов, требований и планов.                            |
| [`project-documents/references/estimates.md`](./project-documents/references/estimates.md)             | Оценка сроков и стоимости по подтверждённому объёму работ.                                        |
| [`figma/index.md`](./figma/index.md)                                                                   | Выбор ветки по виду работы в Figma.                                                               |
| [`figma/references/design-system.md`](./figma/references/design-system.md)                             | Аудит, рефакторинг и внедрение дизайн-системы; переходы к подробным справочникам.                 |
| [`figma/references/typography.md`](./figma/references/typography.md)                                  | Расчёт кегля, высоты строки и межбуквенного интервала.                                            |
| [`figma/references/variables.md`](./figma/references/variables.md)                                    | Коллекции, режимы и проверка привязок.                                                            |
| [`figma/references/spacing.md`](./figma/references/spacing.md)                                        | Измерение отступов, адаптация и расчёт сетки.                                                     |
| [`figma/references/layout-basics.md`](./figma/references/layout-basics.md)                             | Общие правила компоновки элементов Figma и сохранения ручных правок.                              |
| [`figma/references/layout-structure.md`](./figma/references/layout-structure.md)                       | Страницы Figma на сетке с переменными; API-нюансы в соседнем справочнике.                         |
| [`figma/references/design-to-code-sections.md`](./figma/references/design-to-code-sections.md)         | Перенос существующей страницы Figma в код по секциям.                                             |
| [`figma/references/design-to-code-compiler.md`](./figma/references/design-to-code-compiler.md)         | Детерминированная генерация HTML/CSS из данных Figma и числовая проверка.                         |
| [`figma/references/design-to-code-architecture.md`](./figma/references/design-to-code-architecture.md) | Устройство генератора Figma → код, формат IR и этапы его разработки.                              |
| [`figma/references/wireframes.md`](./figma/references/wireframes.md)                                   | Десктопные низкодетализированные вайрфреймы лендингов; переходы к подробным справочникам.         |
| [`macos/index.md`](./macos/index.md)                                                                   | Проектирование и проверка нативных интерфейсов macOS.                                             |
| [`timeweb/index.md`](./timeweb/index.md)                                                               | Развёртывание на Timeweb, DNS, почта и HTTPS.                                                     |
| [`job-application/index.md`](./job-application/index.md)                                               | Персонализированные отклики на вакансии по резюме.                                                |
