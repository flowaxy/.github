# Як працювати з репозиторіями Flowaxy

Діє для всіх репозиторіїв організації, якщо в самому репозиторії немає свого `CONTRIBUTING.md`.
Детальні правила коду — `CLAUDE.md` у `platform`; межі зон і AI-сесій — `AI-SESSIONS.md`; схема репозиторіїв — `REPOS.md`.

## Робоче дерево

Кожен модуль — окремий репозиторій, але всі вони живуть в одному робочому дереві платформи, у своїх папках:

```bash
git clone https://github.com/flowaxy/platform.git flowaxy && cd flowaxy
npm run repos:sync           # плагіни → platform/plugins/<id>, теми → platform/themes/<id>, аддони → addons/…
npm ci && npm run local:setup && npm run dev
```

Портативно на Windows — Flowaxy Kit (`fxkit workspace`).

## Зміна

1. Гілка від `main`: `<тип>/<коротко>` — `feat/billing-invoices-pdf`, `fix/identity-pkce`.
2. Коміти — [Conventional Commits](https://www.conventionalcommits.org/): `feat(billing): …`, `fix(identity): …`,
   `docs`, `refactor`, `test`, `chore`, `security`. Один коміт — одна логічна зміна.
3. Перевірки (CLAUDE.md §6): `npm run check`, тести модуля, svelte-check для `web/`.
4. Pull request за шаблоном; злиття — squash, гілка видаляється автоматично.

## Межі

- Модуль не імпортує код ядра чи іншого модуля — лише `import type` і контракти `@flowaxy/contracts`.
- Контракти змінює лише їхній власник і лише після рішення власника проєкту; несумісна зміна = нова версія контракту.
- Потрібна зміна в чужому репозиторії — issue за шаблоном «Запит до іншої зони».

## Реліз модуля

Підняти `version` у маніфесті → злиття в `main` → тег `v<версія>` (`v1.3.0`, бета — `v1.3.0-beta.1`).
CI збирає і підписує архів, публікує GitHub Release; сервери беруть його самі (REPOS.md §4).

## Ніколи

Секрети, `.env`, `*.local.*`, `deploy/servers.local.md`, `storage/`, ключі підпису — не в git, не в issue, не в логах CI.
