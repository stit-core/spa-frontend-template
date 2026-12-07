---
name: init-service
description: Онбординг свежего форка spa-frontend-template — ведёт путь форк → привязка к поверхности и FSD-карте в соседнем <org>/strategy → стек через /stack-deep-dive → разворот через /de-template, пока проект не перестанет помнить про шаблон. Используй, когда пользователь только что форкнул шаблон или спрашивает, с чего начать новый кабинет из него, и когда видишь неразвёрнутый форк (package.json#name — @stit/spa-frontend-template, учебные слайсы auth/profile/todos/theme на месте). Сам не проектирует и не разворачивает — по очереди передаёт этапы профильным скиллам.
---

# Skill: init-service (оркестратор онбординга)

Оркестратор пути «форк шаблона → свой проект»: ведёт по этапам, а каждый этап выполняет профильный
скилл. Этап не начинается, пока гейт предыдущего не зелёный — артефакты первичны, код пишется по
ним. Полное описание пути для человека — `docs/getting-started.md`; этот скилл его исполняет.

Проект уже развёрнут (своё имя пакета, учебные слайсы удалены) — это обычная работа через
`/smartdev`; новый слайс в развёрнутом проекте — `/scaffold`.

## Pre-flight

- [ ] Форк создан, репо склонирован (Gitea → **Use this template** → `<org>/frontend`)
      внутрь корня проекта `~/git/<org>/frontend` (`origin` не указывает на
      `stit-core/spa-frontend-template`)
- [ ] Подключён канонический шаблон как remote `template` без тегов и с закрытым push
      (для штатных обновлений обвязки через `pnpm template:update` и защиты шаблона от случайного push):
      ```bash
      git remote get-url template >/dev/null 2>&1 ||
        git remote add --no-tags template git@git.stit.tech:stit-core/spa-frontend-template.git
      git remote set-url --push template no_push
      ```
- [ ] `pnpm install` прогнан — скрипт `prepare` поставил lefthook-хуки
- [ ] Если нет — подскажи шаг 0 из `docs/getting-started.md` и дальше не иди

## Этапы

### 1. Привязаться к поверхности и FSD-карте в `<org>/strategy`

- Кабинетная поверхность (`web` рода `app`: экраны `screens/<surface>/`, пакет дизайна `design/` с
  `ready.yaml` и — строго после принятого макета — FSD-карта
  `docs/projects/<slug>/fsd/<surface>/`) проектируется в соседней рабочей копии `<org>/strategy`
  (её `/design-deep-dive` и `/fsd-deep-dive`), не здесь
- Проверить соседнюю рабочую копию: `../strategy` (или `strategy-path`) существует и слой
  `fsd/<surface>/` заведён. Нет — подскажи пользователю следующий шаг: «спроектируй макет и
  FSD-карту в `<org>/strategy` (`/fsd-deep-dive`) и вернись», дальше не иди
- Записать `project-slug` / `strategy-path` / `surface` в `docs/stack/service.md` — по ним
  `/scaffold` и `/de-template` найдут карту
- Гейт этапа: записи карты, нужные первому развороту, — `status: stable`

### 2. Спроектировать стек → `/stack-deep-dive`

- Скилл заводит `docs/stack/*.md` из `docs/stack/_templates/` и ведёт волнами поверх базовых выборов
  шаблона
- Гейт этапа: все 8 артефактов `status: stable`, секции `Generates` непусты

### 3. Развернуть фундамент → `/de-template`

- Гейт перед запуском: стек `stable`; `stable`-записи FSD-карты в `strategy`; нет открытых
  `(**blocker**)` в `state/` `/stack-deep-dive`
- `/de-template` по `stable`-артефактам переименовывает пакет, пишет проектную шапку `README.md` и
  runtime config, снимает META-файлы шаблона, раскладывает собственные слайсы через `/scaffold` и
  после этого удаляет учебные слайсы (`.template/face`)

### 4. Финал

`pnpm check` зелёный → проект самостоятельный и про шаблон не помнит. Сообщи пользователю:
онбординг закрыт, дальше обычный процесс через `/smartdev`; новые `stable`-записи FSD-карты —
`/scaffold`, обновления обвязки из шаблона — `/upgrade` (`pnpm template:update`).

Сам `init-service` артефакты и код не пишет: поверхность и FSD-карта — в `<org>/strategy`, стек —
`/stack-deep-dive`, фундамент — `/de-template`, слайсы — `/scaffold`.
