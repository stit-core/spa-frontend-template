# spa-frontend-template

Шаблон веб-приложения за логином (кабинет, рабочее место, админка) стандарта `stit-core`: React 19.2
с React Compiler 1.0, Vite 8, TypeScript 6, TanStack Router/Query/Form, Zustand, рукописные Zod 4
контракты API, Tailwind v4 на собственном токен-слое, MSW для mock-режима и Lingui 5. ИИ-агенты
(`Claude Code, Codex, Antigravity`) ведут форк `<org>/frontend` через обвязку скиллов и правил,
самопроверяющийся гейт `pnpm check` с негативными фикстурами и мутациями, дотошную верификацию
живого рантайма и строгую FSD-архитектуру без мёртвого кода.

[![License](https://img.shields.io/badge/license-Apache--2.0-2563eb)](LICENSE)
[![Часть stit](https://img.shields.io/badge/stit-открытые_шаблоны-6366f1)](https://github.com/stit-core)
[![Version](https://img.shields.io/badge/version-0.1.0-0ea5e9)](.template/version)
[![Vite](https://img.shields.io/badge/Vite-8-646cff)](#что-внутри)
[![React](https://img.shields.io/badge/React-19.2-149eca)](#что-внутри)
[![Arch](https://img.shields.io/badge/arch-FSD_%2B_Steiger-22c55e)](#что-внутри)

> Разработка ведётся в Gitea (`git.stit.tech/stit-core/spa-frontend-template`), публичное зеркало — [github.com/stit-core/spa-frontend-template](https://github.com/stit-core/spa-frontend-template). Сводная карта стандарта — в [профиле stit-core](https://github.com/stit-core).

## Место в проекте и процесс

Проект стандарта `stit-core` живёт в единой папке `~/git/<org>/`, развёрнутой из шаблона корня
[`harness-template`](https://github.com/stit-core/harness-template) (`<org>/harness`, карта
`CLAUDE.md` / `AGENTS.md`, канон —
[`project-root.md`](https://github.com/stit-core/project-infra-template-compose/blob/main/docs/reference/project-root.md)):
все репозитории клонируются внутрь вложенными папками, а работа ведётся из корня одной сессией
агента. До написания кода продукт, дизайн-система, экраны, макеты, FSD-карта и домены проектируются
в `strategy/` (форк [`business-strategy-template`](https://github.com/stit-core/business-strategy-template)),
а сквозные программы и выкатка идут через хаб `infra/` (форк
[`project-infra-template-compose`](https://github.com/stit-core/project-infra-template-compose)).

```text
~/git/<org>/                      корень проекта (<org>/harness): CLAUDE.md / AGENTS.md, .claude/, .agents/, local/
├─ strategy/                      design-time источник истины: продукт, экраны, дизайн-система, макет, FSD-карта
├─ infra/                         хаб проекта и рантайм VPS: сквозные программы, выкатка (make bump), приёмка
├─ frontend/  ← вы здесь          React SPA на app.${DOMAIN} → nginx-образ в реестр (/release)
├─ backend/                       Go API за /api того же origin и спека openapi.json на теге релиза
└─ site/ <bot>/ mobile/           индексируемый сайт на ${DOMAIN}, Telegram-бот и мобильное приложение
```

Форк `<org>/frontend` реализует кабинетную поверхность (`web` рода `app`, а также `admin`,
`desktop`, `embed`). Он в режиме только для чтения опирается на артефакты `../strategy`
(`docs/projects/<slug>/`): FSD-карту `fsd/<surface>/` (заполняется строго после принятого макета),
карту экранов и ключи текстов `screens/<surface>/` (`map.md`, `texts.md`), пакет дизайна `design/`
(`system.tokens.json`, `design/<surface>/ready.yaml`) и голос продукта `voice*.yaml`. С бэкендом
кабинет общается по **same-origin `/api`** (`https://app.${DOMAIN}/api` → `backend`, без CORS и с
host-only cookie сессии), сверяя Zod-схемы со снимком `openapi.json`, и завершает выпуск
непривилегированным nginx-образом в реестре и блоком `=== INFRA HANDOFF ===` для хаба `infra/`.

Индексируемый сайт под поисковики и ИИ-ответы закрывает соседний шаблон
[`seo-frontend-template`](https://github.com/stit-core/seo-frontend-template) (`<org>/site`). Рядом в
экосистеме работают [`go-backend-template`](https://github.com/stit-core/go-backend-template) поверх
китов [`golibinfra`](https://github.com/stit-core/golibinfra),
[`telegram-bot-template`](https://github.com/stit-core/telegram-bot-template) поверх
[`pylibinfra`](https://github.com/stit-core/pylibinfra) и
[`mobile-template`](https://github.com/stit-core/mobile-template). Полный канон связей —
[`docs/reference/ecosystem.md`](docs/reference/ecosystem.md) (первоисточник — в
[`project-infra-template-compose`](https://github.com/stit-core/project-infra-template-compose/blob/main/docs/reference/ecosystem.md)),
а живой референс кабинета на этом шаблоне — организация
[`stit-core-app`](https://github.com/stit-core-app) (`stit-core-app/frontend`).

## Что внутри

Архитектура — строгий Feature-Sliced Design v2.1 с нисходящими импортами (`app → pages → widgets →
features → entities → shared`) и запретом связей между слайсами одного слоя (держит Steiger и
плагины Biome):

```text
src/app/          bootstrap, провайдеры, роутер (routeTree.gen.ts), семантические токены и темы
src/pages/        маршруты TanStack Router (file-based)
src/widgets/      переиспользуемые композиционные блоки (AppShell и др.)
src/features/     пользовательские сценарии (вход, создание записи, переключение темы)
src/entities/     доменные сущности (Zod-схемы контракта API, запросы, карточки)
src/shared/       клиент API + MSW mock-слой, runtime/build-time config, i18n, observability, UI
e2e/              браузерный смоук Playwright + axe-core по prod-сборке в обеих темах
docker/           двухстадийный Dockerfile, rootless nginx (порт 8080), проверка env и CSP
scripts/          check-gate, mutate, gen-check, validate-plan, accept-image, release, template-update
.gate-fixtures/   негативные фикстуры линтеров, типов, тестов, планов, pre-push и guard-хука
docs/             проектные артефакты стека (docs/stack/) и справочники (docs/reference/)
.claude/ .agents/ правила по темам, 10 скиллов, планы, guard-хук и матрица permissions.deny
.template/        версия обвязки (version), обновляемые пути (paths) и учебное лицо шаблона (face)
```

**Инженерные гарантии, дотошность и ресурсная гигиена:**

- **Никаких подавлений и обходов:** три контура TypeScript (`app`, `test`, `node`) без `as any`;
  ответы API разбираются схемами Zod; любые комментарии-подавления (`eslint-disable`, `biome-ignore`,
  `@ts-expect-error`, `v8 ignore`) и пропуски тестов (`.skip`, `.todo`, `.only`, `.fails`) валят
  гейт, а `pnpm check:gate` проверяет сам гейт на негативных фикстурах.
- **Собственный токен-слой без вендорных UI-китов:** компоненты опираются только на семантические
  CSS-переменные и Tailwind v4 `@theme` (`src/app/styles/index.css`, переключение через
  `data-scheme`), поэтому тема дизайн-системы из `strategy` ложится без переписывания UI.
- **Проверка живого рантайма и граничных режимов:** тесты гоняют реальный путь `apiClient → fetch →
  MSW` (неперехваченный запрос роняет тест), логику страхует мутационный раннер
  (`scripts/mutants.txt`), а `e2e/` проверяет prod-сборку, перезагрузку, ошибки сервера и контраст
  `axe-core` в светлой и тёмной темах без тихих ошибок консоли.
- **Безопасный образ и ресурсная дисциплина:** контейнер работает от `uid 101` с `read_only`,
  `tmpfs: /tmp`, `cap_drop: ALL` и `no-new-privileges`, валидирует формат runtime env до старта
  nginx, отдаёт строгую CSP и проходит машинную приёмку `pnpm accept:image` (в стеке хаба запускается
  под явным `mem_limit` на VPS со стандартом памяти `zram` `zstd`).

**Основные скиллы обвязки (`.claude/skills/` и `.agents/skills/`):**

| Скилл | Назначение |
|---|---|
| `/smartdev` | точка входа сессии: сводка ветки, планов, артефактов, версии обвязки и следующий шаг |
| `/plan` | планирование содержательных задач в `.claude/plans/<slug>.md` и ведение `backlog.md` |
| `/init-service` | оркестратор первичного онбординга форка: привязка к `../strategy` → стек → разворот |
| `/stack-deep-dive` | проектирование 8 платформенных артефактов `docs/stack/*.md` до `status: stable` |
| `/de-template` | одноразовый разворот форка в проект, очистка меты и удаление учебных слайсов |
| `/scaffold` | генерация FSD-слайса (`entity`, `feature`, `widget`, `page`) по `stable`-карте `../strategy` |
| `/triage-failure` | раскрутка падений и багов до первопричины сквозь слои по петле `RED → GREEN` |
| `/infra-handoff` | оформление блока `=== INFRA HANDOFF ===` при смене runtime env, CSP или маршрутов edge |
| `/release` | сборка образа из `HEAD`, приёмка `pnpm accept:image`, тег, push в реестр и handoff хабу |
| `/upgrade` | штатное обновление обвязки форка из `template` трёхсторонним слиянием (`pnpm template:update`) |

## Быстрый старт и форк

Полный пошаговый маршрут потребителя описан в [`docs/getting-started.md`](docs/getting-started.md).

**1. Заведение форка и закрытие push в шаблон:**

Создайте `<org>/frontend` через **Use this template** в Gitea, склонируйте внутрь корня проекта,
подключите канонический шаблон как remote `template` без тегов и сразу закройте в него push:

```bash
cd ~/git/<org> && git clone git@git.stit.tech:<org>/frontend.git && cd frontend
git remote add --no-tags template git@git.stit.tech:stit-core/spa-frontend-template.git
git remote set-url --push template no_push

nvm use && corepack enable && corepack prepare pnpm@10 --activate
pnpm install                              # ставит зависимости и git-хуки lefthook
pnpm gen:msw                              # инициализирует Service Worker MSW в public/
pnpm exec playwright install chromium     # браузер смоука для шага pnpm test:e2e
```

**2. Первичная привязка к проекту:**

В сессии агента (`Claude Code, Codex, Antigravity`) запустите `/smartdev`, затем `/init-service`:
скилл привяжет `docs/stack/service.md` к поверхности в `../strategy`, проведёт через
`/stack-deep-dive` до `status: stable` во всех 8 файлах `docs/stack/*.md` и передаст управление
`/de-template` для генерации проектных слайсов (`/scaffold`) и удаления учебных образцов.

**3. Локальный запуск (mock-first и связка с бэкендом):**

```bash
pnpm dev   # mock-режим по умолчанию → http://localhost:5173
```

Бэкенд на старте не нужен: MSW перехватывает `/api/*` (с `VITE_MOCK_DEVTOOLS=1` в `.env.local`
доступен переключатель сценариев `empty | populated | authenticated | error`). Для работы против
локального бэкенда (`../backend`) укажите в `.env.local` `VITE_API_MODE=real` и
`VITE_API_TARGET=http://localhost:8080` — Vite проксирует same-origin `/api` так же, как edge на
сервере.

**4. Штатное обновление обвязки из шаблона (`/upgrade`):**

```bash
pnpm template:update                        # показать новые теги шаблона и их аннотации
pnpm template:update TO=vX.Y.Z PATHS=-      # перенести обновления путей .template/paths
pnpm install && pnpm check
```

## Команды и гейты

Все операции выполняются через `pnpm <script>` (`package.json`). Перед коммитом, push и отчётом о
готовности обязателен зелёный **`pnpm check`** (его же гоняет `pre-push` в чистой рабочей копии).

| Команда | Назначение |
|---|---|
| `pnpm check` | **полный гейт** (`plan:check`, `deps:check`, `gen:check`, `mutate:check`, `typecheck`, `lint`, `test`, `steiger`, `check:gate`, `build`, `size`, `test:e2e`) — точный состав в [`CLAUDE.md`](CLAUDE.md#гейт) |
| `pnpm dev` / `pnpm build` | dev-сервер Vite (mock-режим по умолчанию) / production-сборка в `dist/` |
| `pnpm test` | Vitest с порогами покрытия по всему `src/` (точечный прогон файла — `pnpm vitest run <путь>`) |
| `pnpm test:e2e` | браузерный смоук Playwright + `axe-core` по prod-сборке в светлой и тёмной темах |
| `pnpm mutate` | мутационный прогон по `scripts/mutants.txt` (`pnpm mutate:check` сверяет якоря в гейте) |
| `pnpm lint` / `pnpm typecheck` | Biome + ESLint (0 предупреждений и подавлений) / три контура `tsc -b` |
| `pnpm steiger` / `pnpm size` | архитектурный линтер FSD / проверка бюджетов бандла `.size-limit.cjs` |
| `pnpm gen` / `pnpm gen:msw` | генерация дерева маршрутов `routeTree.gen.ts` / Service Worker MSW |
| `pnpm accept:image <image>` | машинная приёмка собранного Docker-образа (rootless, read-only, валидация env, CSP, кеш) |
| `pnpm release vX.Y.Z` | выпуск образа из `HEAD`, приёмка, тег, push в реестр и печать `=== INFRA HANDOFF ===` (`/release`) |
| `pnpm template:update` | проверка и трёхсторонний перенос обновлений обвязки из `refs/template/v*` (`/upgrade`) |

Репозиторий отвечает за контур **код → проверенный образ в реестре**. Выкатку тега на сервер и
проверку за edge выполняет хаб `<org>/infra` командами `make bump SVC=frontend TAG=vX.Y.Z` и
`make accept SVC=frontend` по блоку `=== INFRA HANDOFF ===`.

## Документация и статус

| Документ | Содержание |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) / [`AGENTS.md`](AGENTS.md) | операционное ядро, инварианты гейта и маршрутизатор для ИИ-агентов |
| [`docs/README.md`](docs/README.md) | карта документации репозитория и контракт чтения `../strategy` |
| [`docs/getting-started.md`](docs/getting-started.md) | пошаговый путь от форка до своего проекта (`[META]`, удаляется `/de-template`) |
| [`docs/contributing.md`](docs/contributing.md) | устройство обвязки `.claude/` и `.agents/`, гейты и версионирование `.template/` |
| [`docs/stack/README.md`](docs/stack/README.md) | 8 платформенных артефактов стека форка (`/stack-deep-dive`) |
| [`docs/reference/architecture.md`](docs/reference/architecture.md) | слои FSD, сегменты, public API, токен-слой и стек линтеров |
| [`docs/reference/ecosystem.md`](docs/reference/ecosystem.md) | роль кабинета среди шаблонов `stit-core`, операционный флоу и контракты с соседями |
| [`docs/reference/deployment.md`](docs/reference/deployment.md) | контракт Docker-образа, nginx, валидация runtime config, CSP и процедура выпуска |
| [`docs/reference/observability.md`](docs/reference/observability.md) | условное подключение Sentry / GlitchTip по `SENTRY_DSN` и метрики Web Vitals |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) / [`SECURITY.md`](SECURITY.md) | правила вклада в шаблон и политика безопасности образа и секретов |

**Статус шаблона (`v0.1.0`):** FSD-каркас, трёхуровневый контур типов, связка Biome + ESLint +
Steiger, самопроверка гейта на `.gate-fixtures/`, покрытие с храповиком, раннер мутаций, rootless
nginx-образ с приёмкой `pnpm accept:image`, скрипт выпуска `pnpm release` и механизм обновления
форков `pnpm template:update` стабильны и работают в `main`. Дальнейшая программа развития (перевод
учебного эталона на контракт `openapi.json` бэкенд-шаблона и снимок дизайна `strategy`, обновление
пакетов стека и токен-слоя) ведётся по планам
[`.claude/plans/audit-program.md`](.claude/plans/audit-program.md) и
[`.claude/plans/harden-runtime.md`](.claude/plans/harden-runtime.md) (рабочие треки идут в ветках
`audit/harden-runtime` и `audit/ui-foundation`, для новых проектов шаблон берут из `main`),
очередь улучшений — в [`.claude/plans/backlog.md`](.claude/plans/backlog.md).

Открытый шаблон экосистемы [stit-core](https://github.com/stit-core) (вопросы и обратная связь —
Telegram [@gommgo](https://t.me/gommgo)). Распространяется под лицензией **Apache-2.0**
([`LICENSE`](LICENSE)).
