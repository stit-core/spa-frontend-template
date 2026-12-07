# spa-frontend-template — гайд для агентов

Шаблон React SPA: TypeScript 6 / Vite 8 / React 19.2 + Compiler 1.0 /
TanStack Router (file-based) + Query + Form / Zustand / Zod 4 (рукописные
контракты API, без кодогена) / Tailwind v4 / MSW для mock-режима /
Lingui 5 runtime-only i18n / Sentry по DSN + web-vitals /
Biome 2 + ESLint 9 + Steiger / Vitest 4 + Playwright / pnpm 10 / lefthook.

Этот файл (`CLAUDE.md`, симлинк `AGENTS.md -> CLAUDE.md`) — **ядро (always-on) + роутер** для
ИИ-агентов (`Claude Code, Codex, Antigravity`). Детали — в `docs/`, контекстные правила — в
`.claude/rules/` (симлинки `.agents/rules/`, подгружаются по `paths`, когда читаешь файл их темы;
`forward-only` — всегда), процедуры — в `.claude/skills/` (симлинки `.agents/skills/`).
Карта документации — `docs/README.md`.

## Точка входа

Сюда приходят двумя путями, и в обоих работаешь обвязкой этого репо — этот файл,
скиллы, гейт `pnpm check`:

- **из корня проекта `~/git/<org>/`** — оттуда ведётся вся работа: сначала проект
  продумывается в `<org>/strategy`, затем сессия корня (или её фоновый агент)
  приходит сюда, в `frontend/`, с задачей или фазой программы. Сквозная задача —
  программа в `.claude/plans/` хаба `<org>/infra`; её фаза ведётся планом здесь
  (`/plan`, `parent: infra:<slug>`). Итог работы здесь — образ в реестре
  (`/release`); выкатка через хаб — только командой `make bump`;
- **прямым заходом** (сессия в папке репо) — штатный режим; всё, что затрагивает
  окружение и соседей, оформляется блоком `=== INFRA HANDOFF ===` для хаба `<org>/infra`
  (`/infra-handoff` по ходу задачи и `/release` при выпуске образа: новый образ, runtime-ключи env,
  политика CSP, маршруты edge), а уточнения экранов и дизайна — в `<org>/strategy` его скиллами.

Дальше:

- **`/smartdev`** — сводка состояния и следующий шаг. Запускай в начале сессии и
  после `/clear`.
- **Свежий форк шаблона** — путь `docs/getting-started.md`: форк + remote `template` (`no_push`) →
  `/init-service` → проектирование стека (экраны, макет и FSD-карта — в `<org>/strategy`) →
  `/de-template` → свой проект; штатное обновление обвязки — `/upgrade` (`pnpm template:update`).
- **Planning-first.** Содержательное изменение идёт через план — файл в
  `.claude/plans/` (скилл `/plan`: критерии приёмки, шаги с проверками, «Где мы
  сейчас» для продолжения после `/clear`); бэклог — `.claude/plans/backlog.md`.
  Прямая правка — только truly-atomic; багфикс и разбор красного шага гейта — строго через
  `/triage-failure` (воспроизводящий тест → раскрутка до первопричины → фикс).

## Проектирование первично, код вторичен

**Кабинетная поверхность (`web` рода `app`, `admin`, `desktop`, `embed`) проектируется в соседнем
`<org>/strategy`** (форк `business-strategy-template`): экраны и ключи текстов
`screens/<surface>/` (`map.md`, `texts.md`), пакет дизайна `design/` (`system.tokens.json`,
`design/<surface>/ready.yaml`), голос продукта `voice*.yaml` и — строго после принятого макета —
FSD-карта `docs/projects/<slug>/fsd/<surface>/` (entities · features · pages · widgets · app ·
shared-*, ведёт `/fsd-deep-dive`). Этот репо читает их **только на чтение**: `/scaffold` и
`/de-template` разворачивают `stable`-записи в код и сами выводят `src/<layer>/<slice>/` из
kind + slug. С бэкендом (`../backend`, `go-backend-template`) кабинет общается по same-origin `/api`
и сверяет схемы со снимком `openapi.json` на теге релиза. Артефакты платформы — локальные
`docs/stack/` (8 kinds). Код пишется по артефактам, не наоборот. Reference-слайсы `features/auth`,
`pages/profile`, `pages/todos`, `features/theme` (`.template/face`) — учебные образцы: изучить,
затем удалить под свой проект через `/de-template`.

Поиск соседа — соседняя рабочая копия в корне проекта: поля `project-slug` / `strategy-path`
(по умолчанию `../strategy`) / `surface` в `docs/stack/service.md`. Соседа нет —
скиллы подсказывают следующий шаг и не падают.

## Дотошность и гигиена

- **Глубокое многошаговое мышление до действий.** Краткость относится только к ответам человеку,
  никогда — к внутреннему размышлению (`thinking`). Перед планом, архитектурным выбором, правкой
  кода, командами и спавном субагентов прокручивай систему целиком: слои FSD, альтернативы,
  контрпримеры, гонки запросов/мутаций и краевые состояния до полной непротиворечивости.
- **Верификация реального поведения и граничных режимов.** Не останавливайся на первой правдоподобной
  гипотезе или формально зелёной сборке. Проверяй живой контур (`apiClient → fetch → MSW`,
  prod-сборку, nginx-образ) и граничные режимы: холодный старт с пустым `config.js`, перезагрузку
  страницы, пустые и невалидные ответы API (отказ Zod-схемы), сетевые ошибки и истечение сессии
  (`401`/обновление/сброс с очисткой кеша), конкурентные мутации и доступность (`axe`) в обеих темах.
- **Сверка сквозь все слои до первопричины.** Перепроверяй допущения и контракты сквозь весь контур
  (`strategy`: экраны, тексты, токены, FSD-карта ↔ Zod-схемы и UI ↔ MSW-сиды и `openapi.json`
  бэкенда ↔ `docker/nginx-entrypoint.sh`, CSP и `compose/frontend.yml` хаба). При расхождении
  раскручивай первопричину до конца и подтверждай эффект полным `pnpm check`.
- **Чистая архитектура и запрет правок мимо Git.** При замене решения удаляй мёртвый код, старые
  стили/токены, дубли доков и устаревшие блоки мутаций тем же коммитом. Продуктовые и экранные
  изменения сначала фиксируются в `strategy/`, инфраструктурные (включая контейнеры с явным
  `mem_limit` на VPS со стандартом `zram` `zstd`) — в коде и хабе `infra/`; ручные хотфиксы по SSH
  мимо Git запрещены.
- **Чистота консоли/логов и уборка за собой.** Перед закрытием задачи убеждайся в отсутствии тихих
  ошибок консоли браузера, необработанных промисов, нарушений CSP и `WARN`/`ERROR` в логах контейнера;
  временные файлы, пробные сборки, контейнеры и отработанные `git worktree` гарантированно убирай.

## Команды

Единый интерфейс через `pnpm <script>` (`package.json`):

| команда | что делает |
|---|---|
| `pnpm dev` | Vite dev-server, mock-режим по умолчанию |
| `pnpm build` | Vite prod build |
| `pnpm test` | Vitest с покрытием |
| `pnpm test:e2e` | браузерный смоук Playwright по prod-сборке — после `pnpm build`; шаг гейта |
| `pnpm mutate` | мутационный прогон по `scripts/mutants.txt`, вне гейта; новая логика — свои блоки тем же коммитом (правило `tests-pipeline`) |
| `pnpm steiger` | архитектурный линтер FSD |
| `pnpm gen` | дерево маршрутов `src/app/router/routeTree.gen.ts` по `src/pages` (TanStack Router CLI) |
| `pnpm accept:image` | машинная приёмка Docker-образа (rootless, read-only, валидация env, CSP, кеш) |
| `pnpm template:update` | перенос обновлений обвязки шаблона в форк по `.template/paths` (скилл `/upgrade`) |
| `pnpm check` | **гейт** — состав ниже |

Перед claim «готово» / push — **`pnpm check`** (его же гоняет pre-push — на пушимом коммите в свежей рабочей
копии).

### Гейт

`pnpm check` идёт по шагам, первый красный шаг останавливает гейт. Состав описан только здесь —
остальные тексты ссылаются на этот раздел.

| шаг | что судит |
|---|---|
| `plan:check` | форму планов в `.claude/plans/` |
| `deps:check` | lock-файл совпадает с `package.json` |
| `gen:check` | дерево маршрутов и worker MSW совпадают со свежей генерацией; гейт их не пишет |
| `mutate:check` | якоря спецификации мутаций `scripts/mutants.txt`: «было» каждого блока — на месте в коде |
| `typecheck` | типы трёх контуров (`tsc -b`): код кабинета без глобалов Node и Vitest, тесты, Node — конфиги и дым |
| `lint` | Biome — формат, порядок импортов, синтаксические правила; ESLint — правила с типами, правила компилятора React, подпись элемента управления, testing-library, директивы в комментариях, мёртвое присваивание, неверное регулярное выражение; предупреждение и подавление в коде — ошибка, кроме директивы Biome в CSS и JSON |
| `test` | Vitest: упавший тест, `.only`, тест без проверки, тест, который не идёт (пропуск и заглушка в любой форме) или ждёт падения (`.fails`), покрытие ниже порогов `vitest.config.ts` |
| `steiger` | слои FSD, public API, сегменты |
| `check:gate` | гейт на гейт по `.gate-fixtures/`: линтеры с выбором файлов репо, контуры TypeScript, проверки Vitest и сценарии `gen:check`, раннера мутаций, push через lefthook в локальный remote, сообщений commitlint и валидатора планов ловят ровно `expected.json`; guard-хук отказывает каждому обходу `guard.json`; пороги покрытия не ниже пола и объём — весь `src`, вне выбора линтеров — только сборка, отчёты, пакеты, сгенерированное и фикстуры, `forbidOnly` дыма, шаги `check` — по этой таблице, `test` — с покрытием, `lint` — без предупреждений, pre-commit и commit-msg `lefthook.yml` — по конфигу |
| `build` | prod-сборку |
| `size` | бюджеты размера `.size-limit.cjs` |
| `test:e2e` | браузерный дым по сборке шага `build`: вход, охрана, задачи после перезагрузки, выход, ошибка сервера, axe в обеих схемах; нужен Chromium Playwright |

## Готово

Claim «готово» и коммит — только когда:
- `pnpm check` зелёный: CI нет, этот гейт (его же гоняет pre-push на пушимом коммите) — единственная
  проверка изменения;
- новое поведение закрыто тестом по виду кода (правило `tests-pipeline`) включая граничные режимы,
  новая логика — блоками мутаций, путь пользователя — сценарием смоука `e2e/smoke.spec.ts`, а старый
  мёртвый код и временные файлы убраны тем же коммитом;
- в консоли браузера и логах прогона нет тихих ошибок, неперехваченных запросов и нарушений CSP;
- сменилась конвенция — правило, скилл и доки о ней обновлены тем же коммитом; новое правило гейта приходит с
  нарушением в `.gate-fixtures/` и строкой `expected.json`;
- вход, сессия, охрана маршрутов, runtime-config — проверка безопасности; задета инфра-поверхность
  (образ, ключ env, CSP, маршрут edge) — handoff для хаба (`/infra-handoff`, `/release`).

## Карта: где что

| Тема | Где |
|---|---|
| Архитектура FSD, слои, public API | `docs/reference/architecture.md` + правило `fsd-architecture` |
| Экосистема: 8 шаблонов + 2 библиотеки, корень проекта и соседи, когда SPA / когда сайт, контракты, флоу | `docs/reference/ecosystem.md` |
| Наблюдаемость (Sentry, web-vitals) | `docs/reference/observability.md` |
| Контракт образа и выкатка (Dockerfile, nginx, runtime config, CSP) | `docs/reference/deployment.md` |
| Тесты, граничные режимы и мутации | правило `tests-pipeline` |
| env, секреты, runtime config | правило `env-local` |
| UI-компоненты (свои, на собственном токен-слое) | правило `shared-ui` |
| FSD-карта (8 kinds, cross-repo) | `../strategy/docs/projects/<slug>/fsd/<surface>/` (канон слоя — `../strategy/docs/projects/_template/fsd/README.md`) |
| Stack-артефакты (8 kinds) | `docs/stack/README.md` |
| Путь потребителя шаблона: форк → свой проект | `docs/getting-started.md` |
| Устройство `.claude`/`.agents`-обвязки и `.template/` | `docs/contributing.md`, `CONTRIBUTING.md` |
| Forward-only, чистота без хвостов, комментарии | правила `forward-only`, `comments` |

## Стиль кода (инварианты)

- **Biome formatter** + **ESLint flat config** обязательны (`pnpm lint`); одно правило — один
  судья: синтаксическое правило — в `biome.jsonc` (своё — плагином GritQL в `biome-plugins/`),
  правило с типами, компилятора React и то, чего у Biome нет, — в `eslint.config.js`
- **TypeScript strict** (`verbatimModuleSyntax`, `noUncheckedIndexedAccess`, …) —
  без `as any`; три контура — `tsconfig.app.json` (кабинет), `tsconfig.test.json`,
  `tsconfig.node.json`; в коде кабинета ответ API и чужой ввод разбираются схемой Zod,
  а не приводятся к типу (ESLint `no-unsafe-type-assertion`)
- **Подавлений в коде нет**: директива линтера, TypeScript или покрытия (`eslint-disable`,
  `biome-ignore`, `@ts-expect-error`, `v8 ignore`) в любом месте комментария, а `start` и `stop`
  покрытия — и в строке кода, — ошибка `pnpm lint`; исключение из правила — блок `biome.jsonc`
  или `eslint.config.js` с причиной.
  Директиву Biome в CSS и JSON гейт не видит — исключение там тоже только блоком `biome.jsonc`
- **React Compiler 1.0** (`compilationMode: infer`) — код пишется без ручных
  `useMemo`/`useCallback`/`memo`: их импорт, как и `import * as React`, — ошибка Biome
  (compiler-правила `eslint-plugin-react-hooks` ловят нарушения Rules of React)
- **FSD-импорты** строго нисходящие и только через public API — без deep-import
  `@/<layer>/<slice>/<segment>/…` (Steiger); реэкспорт — только из своего каталога
  или пакета, у `@x`-файла сущности — из своего слайса (плагин Biome
  `biome-plugins/reexport-own-dir.grit`)
- **Public API** — `index.ts` на каждом слайсе/сегменте sliceless-слоя, explicit
  re-exports, без `export *`
- **UI-компоненты пишутся в проекте** на собственном токен-слое
  (`app/styles/index.css`): семантические токены вместо сырых цветов и размеров,
  вендорные UI-киты (Material UI, shadcn, chakra…) не подключаются (правило `shared-ui`)
- **Комментарии** — только WHY, кратко (правило `comments`)

## Git-процесс

- **Conventional Commits**: `feat|fix|refactor|docs|test|chore|meta|perf|style`,
  формат `<type>(<scope>)?: <subject>`, subject ≤ 72, строки тела ≤ 100
- **Push в `main` разрешён** (прямой или через PR); линейная история
- Хуки ставит `pnpm install` (скрипт `prepare` — `lefthook install`), хук без lefthook — отказ:
  pre-commit — последовательно Biome и ESLint по staged, типы, Steiger, планы; commit-msg —
  commitlint; pre-push — скрипт lefthook `.lefthook/pre-push/pre-push.sh` → `scripts/pre-push.sh`:
  файлы секретов и сообщения пушимых коммитов, затем `pnpm check` на пушимом коммите в свежей рабочей
  копии рядом с репо с установкой из его lock-файла

## Границы

### Делать всегда
- Cross-feature — только через подъём в entities/shared или композицию в widget/page
- Побочные эффекты — в `app/init.ts` или в Query (`queryFn`/`mutationFn`), не в
  рендере: рендер обязан быть чистым (Rules of React, на них опирается компилятор)
- При правке `docs/stack/*.md` — следить за `status: stable` и `Generates`-секцией;
  FSD-карта правится только в `<org>/strategy` (его `/fsd-deep-dive`), не здесь

### Сначала спросить
- Ослабить гейт — выключить или смягчить правило, урезать фикстуры и `expected.json`, понизить пороги, снять блок
  мутаций, флаг или шаг (`package.json#scripts`, `biome.jsonc`, `biome-plugins/`, `eslint.config.js`,
  `steiger.config.ts`, `tsconfig*.json`, `vitest.config.ts`, `e2e/playwright.config.ts`, `.size-limit.cjs`,
  `.commitlintrc.cjs`, `lefthook.yml`, `.lefthook/`, `scripts/`, `.gate-fixtures/`, `.claude/`) — только по явной
  просьбе пользователя
- Правка `docker/*`, `.npmrc`, `package.json#dependencies` без записи в `docs/stack/dependencies.md`
- Удаление reference-слайсов вручную (это работа `/de-template`)
- Изменение FSD-структуры (новый слой, переименование сегментов)

Хуки не обходятся: пропуск pre-push — решение человека, руками. Из сессии guard-хук
`.claude/hooks/guard-bash.sh` отказывает `git commit -n`, `--no-veri…`, force-push и `push --mirror`,
`core.hooksPath`, переменным lefthook, `lefthook uninstall` и записи в `.git/hooks` и
`lefthook-local` — и в теле `bash -c "…"`, `eval "…"`, `bash <<EOF`. Это страховка от удобного
обхода, а не от обфускации: пределы перечислены в шапке хука, сценарии — `.gate-fixtures/guard.json`
(`pnpm check:gate`); обходы и разрушительные команды закрывают ещё и deny-правила
`.claude/settings.json` — по тексту команды целиком, поэтому сообщение коммита с такими словами идёт из
файла (`git commit -F`). `.env`, `.env.*` (кроме `.env*.example`), `.agent-session*`, `*.pem`, `*.key`
не коммитятся (`.gitignore`, pre-push), инструменты Read и Edit к ним закрыты deny, Edit — и к
`routeTree.gen.ts`, `.git/hooks`, `lefthook-local`.

## Долгосрочное знание

Авто-память Claude Code не используется: `autoMemoryEnabled: false`, запись в её каталог
закрыта deny-правилом `.claude/settings.json`. Не предлагай «сохранить в память» — знание, которое должно
пережить сессию, записывается в репо: `CLAUDE.md`, `.claude/rules/`, `state/`
скиллов, `docs/`.
