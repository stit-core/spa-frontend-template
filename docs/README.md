# docs/ — карта документации

Документация — **источник истины** для всего, что разворачивается в коде.
Артефакты платформы (`docs/stack/`) заполняет `/stack-deep-dive` до
`status: stable`; кабинетная поверхность и FSD-карта проектируются в соседнем
`<org>/strategy` (см. ниже). По `stable`-артефактам `/de-template` разворачивает
фундамент проекта, а `/scaffold` — отдельные слайсы.

## Слои

| Каталог | Вопрос | Вход |
|---|---|---|
| [`stack/`](./stack/README.md) | **на какой платформе работает кабинет** (8 артефактов стека) | `/stack-deep-dive` |
| [`reference/`](./reference/) | **архитектура, экосистема и контракт образа** (стационарные справочники) | вручную / `pnpm template:update` |

## Внешние артефакты (`<org>/strategy` и `<org>/backend`)

Проектирование продукта живёт в соседней рабочей копии `<org>/strategy` (форк
`business-strategy-template`; поиск задают поля `project-slug`, `strategy-path` — по умолчанию
`../strategy` — и `surface` в `docs/stack/service.md`), внутри `docs/projects/<slug>/`:

- **`fsd/<surface>/`** — FSD-карта поверхности (8 файлов слайсов: `entities`, `features`, `pages`,
  `widgets`, `app`, `shared-*`, заполняется строго после принятого макета) — **первичный вход
  `/scaffold` и `/de-template`**; ведётся там скиллом `/fsd-deep-dive`, здесь читается только на
  чтение.
- **`screens/<surface>/`** — карта экранов `map.md` (маршруты, охрана доступа, состояние в адресе),
  ключи текстов `texts.md`, потоки и оболочки.
- **`design/` и `design/<surface>/`** — пакет дизайна (`system.tokens.json`, `DESIGN.md`),
  манифест готовности `ready.yaml` и голос продукта `voice*.yaml`.
- **`vision.md`, `surface.md`, `interface/<surface>/`, `services/<svc>/domains/<ctx>/`** — контекст
  продукта, Карта реализации историй (`story-map.yaml`, `ia.yaml`), объекты глоссария и доменные
  сущности бэкенда.

Контракт HTTP API по same-origin `/api` сверяется со спекой `openapi.json` на теге релиза соседней
рабочей копии `../backend` (`go-backend-template`). Чтение соседей строго одностороннее: этот
репозиторий в `../strategy` и `../backend` не пишет.

## Справочники и руководства

- [`reference/architecture.md`](./reference/architecture.md) — слои FSD, сегменты, public API, токен-слой и стек линтеров
- [`reference/ecosystem.md`](./reference/ecosystem.md) — место в экосистеме `stit-core` (8 шаблонов + 2 библиотеки), корень проекта, операционный флоу и контракты с соседями
- [`reference/deployment.md`](./reference/deployment.md) — Dockerfile, rootless nginx, валидация runtime config, CSP, приёмка образа и выпуск
- [`reference/observability.md`](./reference/observability.md) — подключение Sentry / GlitchTip по `SENTRY_DSN` и метрики Web Vitals
- [`getting-started.md`](./getting-started.md) — пошаговый старт для потребителя шаблона (`[META]`: `/de-template` его удаляет)
- [`contributing.md`](./contributing.md) — устройство обвязки `.claude/` и `.agents/`, гейты и обновление `.template/` (наследуется форком)

## Forward-only и чистота без хвостов

Все артефакты фиксируют только текущее устройство и активные планы (`.claude/plans/`). Без журналов
«было/стало», без обратных changelog в прозе и без следов отменённых решений: при замене решения
старые описания и мёртвый код удаляются тем же коммитом. История живёт в `git log`.
