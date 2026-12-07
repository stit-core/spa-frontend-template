---
name: de-template
description: Развернуть форк spa-frontend-template в самостоятельный проект по stable-артефактам — локальный docs/stack и FSD-карта поверхности из соседнего <org>/strategy (docs/projects/<slug>/fsd/<surface>/) — имя пакета, README, runtime config, снятие META-файлов, свои слайсы через /scaffold и затем удаление reference-слайсов auth/profile/todos/theme. Используй, когда пользователь просит развернуть фундамент или превратить форк шаблона в свой проект, и когда /init-service дошёл до этапа разворота (стек и нужные записи FSD-карты stable). Запускается один раз на форке и никогда — на каноническом репозитории шаблона.
---

# Skill: de-template (движок развёртывания)

Превращает форк шаблона в проект, который ничего не помнит про
`spa-frontend-template`. Читает **stable**-артефакты — локальный `docs/stack`
(секции `Generates`) и FSD-карту поверхности из соседней рабочей копии `<org>/strategy`
(`<strategy-path>/docs/projects/<slug>/fsd/<surface>/`; поиск — поля в
`docs/stack/service.md`, по умолчанию `../strategy`) — и разворачивает фундамент
обычными правками рабочего дерева, которые пользователь проверяет как любой diff.

Запускается **один раз** на форке. Финал — зелёный `pnpm check` и проект
без следов шаблона. Стек или карта ещё не `stable` — сначала `/stack-deep-dive`
здесь и `/fsd-deep-dive` в `<org>/strategy`. Проект уже развёрнут (своё
`package.json#name`, учебные слайсы удалены) — это обычная работа через
`/smartdev`.

## Гейт перед запуском (проверить до любых правок)

1. **Не канонический шаблон.** Сначала проверь `origin` репозитория:
   ```bash
   origin=$(git remote get-url origin 2>/dev/null || true)
   if printf '%s\n' "$origin" | grep -Eq '[:/]stit-core/spa-frontend-template(\.git)?/?$'; then
     echo "STOP: канонический репозиторий шаблона ($origin) — /de-template здесь запускать запрещено"
     exit 1
   fi
   ```
   Если `origin` указывает на `stit-core/spa-frontend-template` — **безусловный СТОП**. Если `origin`
   не задан или `package.json#name` всё ещё `@stit/spa-frontend-template`, явно уточни у
   пользователя, что это форк или тестовая копия: разворот переименовывает пакет и удаляет учебные
   слайсы.

2. **Артефакты stable.** Все 8 stack-kind имеют `status: stable`, все
   `Generates` непусты:
   ```bash
   for k in service runtime config routing api styling observability dependencies; do
     grep -q '^status: stable' "docs/stack/$k.md" || { echo "STOP: docs/stack/$k.md не stable"; exit 1; }
   done
   ```
   FSD-карта: `fsd/<surface>/` в `strategy` существует; записи, нужные первому
   развороту (Phase B), — `status: stable` (проверить по колонке `status`
   их таблиц; сомнение → `/fsd-audit <slug>` на стороне `strategy`).

3. **State stack-deep-dive чист** (blocker'ы FSD-карты живут в дереве `state`
   `strategy` — их проверяет его `/fsd-audit`):
   ```bash
   grep -RlE '\*\*blocker\*\*' .claude/skills/stack-deep-dive/state/ 2>/dev/null \
     && echo "STOP: открытые blocker'ы в state — добей сначала" \
     || echo "OK"
   ```

## Phase A — детерминированная механика

### A.1 Имя пакета

Источник: `docs/stack/service.md § Идентичность` (поля `scope`, `repository`).
`.claude/` и `.template/` исключены: скиллы и метаданные по шаблонному имени отличают неразвёрнутый
форк.

```bash
NEW_NAME=<scope из service.md>
git grep -lF '@stit/spa-frontend-template' -- . ':!.claude' ':!.template' | xargs sed -i "s|@stit/spa-frontend-template|$NEW_NAME|g"
pnpm install
```

Проверь `head -2 package.json` — `"name": "$NEW_NAME"`.

### A.2 README

Из `docs/stack/service.md`: имя, scope, назначение, ссылки на соседние репозитории проекта. Замени
шаблонную шапку `README.md` на проектную, убери упоминания «шаблон» / «форкни».

### A.3 Runtime config

Новые ключи из `docs/stack/config.md § Runtime config keys` с дефолтами проекта
ложатся в каждое место нового ключа — список в `docs/reference/deployment.md § Runtime config`.
`public/config.js` остаётся пустой dev-заглушкой — в dev работают дефолты схемы.

### A.4 Снятие шаблонной меты

- Удали `docs/getting-started.md` (`[META]`) вместе со ссылками на него (`README.md`,
  `docs/README.md`, `CLAUDE.md`).
- Если проект снимает одноразовые скиллы онбординга, удаляй `.claude/skills/{init-service,de-template}`
  синхронно вместе с симлинками `.agents/skills/{init-service,de-template}` (в `.template/paths` они
  не входят, поэтому `pnpm template:update` их не воскресит и битых симлинков не создаст).
- `docs/contributing.md` — оставь (обвязка наследуется), переформулируй под проект.
- `.claude/plans/` — форк стартует без планов шаблона: удали планы шаблона, оставь только
  `backlog.md` со строкой `_пусто_`.

## Phase B — свои слайсы

По `stable`-записям FSD-карты `strategy`
(`<strategy-path>/docs/projects/<slug>/fsd/<surface>/`) по очереди вызывай `/scaffold`
для собственных слайсов:

- `entities/*` из `entities.md` карты (по таблице)
- `features/*` из `features.md`
- `widgets/*` из `widgets.md`
- `pages/*` из `pages.md`

После каждого `/scaffold` — `pnpm steiger` должен оставаться зелёным.

## Phase C — удаление учебных reference-слайсов

Учебные слайсы шаблона (`.template/face`) — живой образец, поэтому удаляются только после Phase B,
когда собственные слайсы сгенерированы и работают. Что удалить, что заменить и как пересобрать
mock-слой и блоки мутаций без мёртвых хвостов — чеклист **`references/prune.md`**.

## Финал

`pnpm check` зелёный, битых симлинков в `.agents/` и временных файлов нет. Сообщи пользователю:
онбординг закрыт, дальше через `/smartdev` → `/plan` → `/scaffold` (обновления обвязки — `/upgrade`).
