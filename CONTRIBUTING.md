# Вклад в spa-frontend-template

Это форкаемый шаблон React SPA стандарта `stit-core`. Вклад полезен, когда он делает шаблон чище,
надёжнее или удобнее для команд и ИИ-агентов (`Claude Code, Codex, Antigravity`), разворачивающих из
него свой кабинет, — а не когда он зашивает специфику конкретного продукта.

## С чего начать

- Прочитай `CLAUDE.md` (`AGENTS.md` — ядро и роутер), `docs/README.md` (карта документации) и
  `docs/contributing.md` (устройство обвязки `.claude/`, `.agents/` и `.template/`);
  слои FSD — `docs/reference/architecture.md`.
- Подними окружение:

  ```bash
  nvm use && corepack enable && corepack prepare pnpm@10 --activate
  pnpm install                              # зависимости и git-хуки lefthook (скрипт prepare)
  pnpm gen:msw                              # Service Worker для MSW в public/
  pnpm exec playwright install chromium     # браузер смоука — шаг гейта pnpm check
  pnpm dev                                  # mock-режим → http://localhost:5173
  ```

- Reference-слайсы (`features/auth`, `pages/profile`, `pages/todos`, `features/theme`, см.
  `.template/face`) — учебные образцы (изучить, затем удалить в форке через `/de-template`); правки
  в них уместны только если улучшают сам эталон.

## Принципы, дотошность и гигиена

- **FSD строго нисходяще** — `app → pages → widgets → features → entities → shared`. Между слайсами
  одного слоя импорт запрещён; только вниз через явный public API `index.ts` (без `export *`).
  Границы держит Steiger, реэкспорт мимо своего каталога — плагин Biome.
- **Собственный токен-слой.** UI-компоненты пишутся в проекте поверх семантических токенов
  `src/app/styles/index.css` (`data-scheme`), без вендорных UI-китов (`shared-ui`).
- **Секреты не в бандле и same-origin `/api`.** Access-token живёт в httpOnly-cookie бэкенда, не в
  `localStorage`; в `import.meta.env.VITE_*` и `window.__APP_CONFIG__` — только публичные параметры
  (`env-local`).
- **Инженерная дотошность.** Не останавливайся на формально зелёной сборке: проверяй реальный
  рантайм (`apiClient → fetch → MSW`, prod-сборку, приёмку образа `pnpm accept:image`), граничные
  режимы (холодный старт, перезагрузка, невалидные ответы, `401`, доступность `axe` в обеих темах) и
  отсутствие тихих ошибок консоли/логов; новое правило гейта сопровождай негативной фикстурой в
  `.gate-fixtures/` и записью в `expected.json`.
- **Forward-only и чистота без хвостов.** Документация и код описывают только текущее устройство:
  при замене решения старый код, мёртвые экспорты, дубли доков и временные файлы удаляются тем же
  коммитом.

## Версия обвязки и обновления форков

Шаблон версионирует обвязку в `.template/`, чтобы развёрнутые форки подтягивали улучшения правил,
скиллов, скриптов и конфигов гейта трёхсторонним слиянием git через `pnpm template:update`
(скилл `/upgrade`):

- `.template/version` — текущая версия обвязки шаблона (`vX.Y.Z`);
- `.template/paths` — перечень обвязочных путей (`AGENTS.md`, `.claude/{hooks,rules,settings.json}`,
  `.agents/rules`, 8 обновляемых скиллов в `.claude/skills/*` и `.agents/skills/*` без одноразовых
  `init-service` и `de-template`, `scripts`, `.gate-fixtures`, `docker`, стационарные доки);
- `.template/face` — маркеры и учебные слайсы шаблона, снимаемые `/de-template`.

Теги шаблона скачиваются форками из remote `template` (`--no-tags`, `push = no_push`) в
изолированное пространство `refs/template/v*`. Аннотация релизного тега шаблона проверяется
командой `pnpm template:update --annotation vX.Y.Z` (`docs/contributing.md § Версия обвязки`).

## Форк, issue, PR и гейт

- **Issue** — для багов и предложений: что наблюдается, как воспроизвести, ожидаемый исход.
- **PR** — сфокусированный diff с понятным обоснованием «зачем». Правки `docker/*`, `.npmrc`,
  `package.json#dependencies`, конфигурации гейтов или FSD-структуры обосновывай отдельно.
- **Перед PR и push** прогони полный гейт (его же запускает `pre-push` в свежей рабочей копии) и
  убедись в чистоте симлинков `.agents/*`:

  ```bash
  pnpm check    # полный гейт: состав — CLAUDE.md § Гейт
  ```

- **Conventional Commits** (commitlint, по-русски): `<type>(<scope>)?: <subject>`, `subject ≤ 72`,
  строки тела `≤ 100`. Типы: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `meta`, `perf`,
  `style`.

## Стиль

Ясно и плотно, без воды. **Biome formatter** + **ESLint flat config** обязательны, **TypeScript
strict** (без `as any`), подавлений в коде нет (`CLAUDE.md § Стиль кода`). React Compiler
(`compilationMode: 'infer'`) компилирует компоненты и хуки — без ручных
`useMemo`/`useCallback`/`memo`. Комментарии — только когда WHY неочевидно.

## Лицензия

Отправляя вклад, ты подтверждаешь его выпуск под лицензией **Apache-2.0** (см. `LICENSE`).
