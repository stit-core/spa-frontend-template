# Getting Started

> [META] Этот файл предназначен **только для потребителя шаблона**.
> `/de-template` удаляет его при первом разворачивании в проект.

## Что это

Шаблон React SPA на TypeScript для проектов стандарта `stit-core`: строгий FSD под Steiger,
TanStack Router/Query/Form, MSW для mock-режима, собственные UI-компоненты на семантическом
токен-слое. После форка ты пройдёшь этапы привязки и проектирования стека, и репозиторий
развернётся в самостоятельный кабинет проекта, не помнящий про шаблон.

Проект живёт в одной папке — корне `~/git/<org>/` (`harness-template`): форк клонируется внутрь
вложенной папкой (`~/git/<org>/frontend`), и задачи приходят сюда из корня в сессии ИИ-агента
(`Claude Code, Codex, Antigravity`). До написания кода кабинетная поверхность (`web` рода `app`)
проектируется в `<org>/strategy` (экраны `screens/<surface>/`, пакет дизайна `design/` с
`ready.yaml` и — после принятого макета — FSD-карта `fsd/<surface>/`); выкатка образа уходит через
хаб `<org>/infra` (`make bump SVC=frontend`). Место репо среди соседей —
`docs/reference/ecosystem.md`.

## Путь

```text
0. Use this template на Gitea → клон в ~/git/<org>/frontend → remote template (no_push) → pnpm install
1. /smartdev          → сводка состояния и выбор следующего шага
2. /init-service      → оркестратор онбординга:
   ├─ привязка к поверхности и FSD-карте из ../strategy (ведёт его /fsd-deep-dive)
   ├─ /stack-deep-dive → проектирование стека (docs/stack/*)
   ├─ гейт: stack stable + stable-записи FSD-карты + state чист
   └─ /de-template    → разворот фундамента, /scaffold для каждого своего
                        слайса, затем удаление учебных reference-слайсов
3. pnpm dev           → кабинет работает в mock-режиме из коробки
4. с появлением бэка  → Zod-схемы сущностей по openapi.json, VITE_API_MODE=real
5. pnpm check → /release → образ в реестр → выкатка через хаб <org>/infra (make bump)
```

## Шаг 0: подготовка

В клоне форка (`~/git/<org>/frontend`) подключи шаблон как remote `template` без тегов и сразу
закрой в него push — иначе случайный push проекта уйдёт в шаблон и его зеркало на GitHub:

```bash
git remote add --no-tags template git@git.stit.tech:stit-core/spa-frontend-template.git
git remote set-url --push template no_push
```

Установи окружение, зависимости, git-хуки и браузер смоука:

```bash
# Node 24 (через nvm/asdf)
nvm use

# pnpm 10 через corepack
corepack enable
corepack prepare pnpm@10 --activate

# Зависимости и git-хуки (скрипт prepare — lefthook install)
pnpm install

# Браузер смоука — шаг гейта pnpm check
pnpm exec playwright install chromium
```

## Шаг 1: `/smartdev`

В сессии агента (`Claude Code, Codex, Antigravity`):

```text
/smartdev
```

Скилл покажет ветку, активные планы, версию обвязки шаблона и состояние артефактов. На свежем форке
он направит в `/init-service`.

## Шаг 2: `/init-service`

Оркестратор сам проводит по этапам:

1. **Привязка к поверхности и FSD-карте** — экраны, макет и карта слайсов проектируются в соседней
   рабочей копии `<org>/strategy` (`docs/projects/<slug>/fsd/<surface>/`, скилл `/fsd-deep-dive`);
   здесь заполняются поля `project-slug`, `strategy-path` (по умолчанию `../strategy`) и `surface`
   в `docs/stack/service.md`. Если соседа рядом нет — скилл подскажет следующий шаг и не упадёт.
2. **`/stack-deep-dive`** — заполняет 8 артефактов
   `docs/stack/{service,runtime,config,routing,api,styling,observability,dependencies}.md`
   поверх базовых выборов шаблона до `status: stable`.
3. После перевода стека и нужных записей FSD-карты в `stable` запускает **`/de-template`** —
   переименование пакета, проектная шапка `README.md`, runtime config, собственные слайсы через
   `/scaffold`, затем удаление учебных слайсов (`.template/face`).

## Шаг 3: разработка и подключение бэкенда

```bash
pnpm dev              # mock-режим по умолчанию (VITE_API_MODE=mock)
```

С `VITE_MOCK_DEVTOOLS=1` в `.env.local` (шаблон — `.env.local.example`) в левом нижнем углу
появляется мини-панель переключателя mock-сценариев (`empty | populated | authenticated | error`).
Состояние mock-данных сохраняется в `localStorage` (`app.mock.db.v1`), кнопка **reset** сбрасывает
его к начальному сиду.

Когда рядом поднят локальный бэкенд (`../backend` из `go-backend-template`):

```bash
# .env.local
VITE_API_MODE=real
VITE_API_TARGET=http://localhost:8080
```

В браузере кабинет всегда обращается к **same-origin `/api`** своего адреса (один origin без CORS,
host-only cookie сессии и `CSP connect-src 'self'`): в dev-режиме Vite проксирует запросы `/api` на
локальный `VITE_API_TARGET` (`http://localhost:8080`), а на сервере маршрут
`https://app.<DOMAIN>/api` ведёт на сервис `backend` через edge хаба `<org>/infra`. Контракт API
описывается рукописными Zod-схемами в `src/entities/<name>/model/schema.ts` по спеке `openapi.json`
на теге релиза `../backend`; ответы разбираются схемой прямо в `queryFn`/`mutationFn`.

## Штатное обновление обвязки из шаблона

Новые версии правил, скиллов, скриптов и конфигов гейта из канонического шаблона переносятся в
развёрнутый форк трёхсторонним слиянием git (процедура — скилл `/upgrade`):

```bash
pnpm template:update                        # список новых тегов обвязки и их аннотации
pnpm template:update TO=vX.Y.Z PATHS=-      # перенести изменения путей .template/paths
```

## Гейт перед push

```bash
pnpm check   # полный гейт: состав — CLAUDE.md § Гейт
```

Хук `pre-push` гоняет тот же гейт на пушимом коммите в свежей рабочей копии рядом с репозиторием.

## Когда что-то идёт не так

- **`/smartdev`** покажет состояние репозитория и назовёт один конкретный следующий шаг.
- **Упал тест, линтер или шаг гейта** → разбор через `/triage-failure` (багфикс начинается строго с
  воспроизводящего теста и раскрутки до первопричины).
- **Изменились runtime-ключи env, CSP или требования к edge** → оформи блок `/infra-handoff` для
  хаба `<org>/infra`.
- **Артефакты не stable** → стек добивает `/stack-deep-dive` здесь; макет и FSD-карту —
  `/design-deep-dive` и `/fsd-deep-dive` в `<org>/strategy`.
- **Учебные слайсы мешают** — удаляются через `/de-template` (`references/prune.md` и
  `.template/face`).
