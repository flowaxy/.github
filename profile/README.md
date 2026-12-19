<p align="center">
  <a href="https://flowaxy.com"><img src="./banner.svg" alt="Flowaxy — платформа для хостингу, сайтів, застосунків і ШІ" width="100%"></a>
</p>

<p align="center">
  <a href="https://flowaxy.com"><img alt="flowaxy.com" src="https://img.shields.io/badge/flowaxy.com-e5383b?style=flat-square&labelColor=0f131a"></a>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0f131a?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Svelte 5" src="https://img.shields.io/badge/Svelte%205-0f131a?style=flat-square&logo=svelte&logoColor=white">
  <img alt="Node.js 22" src="https://img.shields.io/badge/Node.js%2022-0f131a?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="MariaDB" src="https://img.shields.io/badge/MariaDB-0f131a?style=flat-square&logo=mariadb&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-0f131a?style=flat-square&logo=kotlin&logoColor=white">
  <img alt="Tauri" src="https://img.shields.io/badge/Tauri-0f131a?style=flat-square&logo=tauri&logoColor=white">
</p>

<p align="center"><b>Одна екосистема для бізнесу в інтернеті</b> — хостинг і домени, сайти й магазини, білінг, підтримка,<br>
мобільні й десктопні застосунки та ШІ-інструменти. Модульна платформа: ядро + незалежні плагіни.</p>

<br>

## `01` Продукти

| | Продукт | Що це |
|:-:|---|---|
| 🧩 | **Flowaxy Platform** | Ядро і панелі: консоль, адмінка, реселер, кабінет клієнта. Понад 50 плагінів — від білінгу до студії відео |
| 📱 | **Flowaxy для Android** | Нативні застосунки панелей, **Flowaxy Store** і **Flowaxy Browser** з оновленнями з платформи |
| 🌐 | **Flowaxy Browser** | Браузер для Windows і Android: вхід через Flowaxy, синхронізація з наскрізним шифруванням |
| 🛠️ | **Flowaxy DevStack** | Локальне середовище веб-розробки для Windows: PHP, MariaDB, Node.js, домени `*.test` з HTTPS |
| ⚡ | **Flowaxy Studio** | Середовище розробки плагінів і тем платформи: робочий простір, перевірки, релізи |
| 🔌 | **Flowaxy для CMS** | SEO і вхід через Flowaxy для **WordPress**, **OpenCart** і **XenForo** |

## `02` Архітектура

```mermaid
flowchart LR
  subgraph P["Платформа"]
    C["Ядро<br/>packages · system"] --- K{{"Контракти<br/>хуки · події"}}
    K --- M1["Плагіни"] & M2["Теми"]
  end
  ID["identity<br/>OAuth 2.0 / OIDC"] -.-> A["Android · Browser<br/>DevStack · Studio"] & W["WordPress · OpenCart<br/>XenForo"]
  P --> R[("GitHub Releases<br/>підписані артефакти")] --> S["Сервери<br/>оновлювач"]
  ID --- K
```

- **Ізоляція модулів.** Плагін не імпортує код ядра чи іншого плагіна — лише контракти, хуки й події; кожен доступ — через задекларовані права.
- **Окремий репозиторій для кожного модуля.** Своя версія, свій реліз; разом вони збираються в одному робочому дереві.
- **Оновлення без SSH.** Сервери самі беруть підписані релізи з GitHub, перевіряють сумісність, мігрують і вміють відкотитись.

## `03` Репозиторії

| Група | Де шукати |
|---|---|
| Ядро | [`platform`](https://github.com/flowaxy/platform) |
| Плагіни | [`plugin-*`](https://github.com/orgs/flowaxy/repositories?q=plugin-) — білінг, хостинг, домени, сайти, ШІ, месенджер, LMS, трейдинг… |
| Теми | [`theme-*`](https://github.com/orgs/flowaxy/repositories?q=theme-) |
| Аддони для CMS | [`addon-*`](https://github.com/orgs/flowaxy/repositories?q=addon-) — WordPress (`wp`), OpenCart (`oc`), XenForo (`xf`) |
| Застосунки | [`app-android`](https://github.com/flowaxy/app-android) · [`app-browser`](https://github.com/flowaxy/app-browser) · [`app-devstack`](https://github.com/flowaxy/app-devstack) · [`app-studio`](https://github.com/flowaxy/app-studio) · [`desktop-kit`](https://github.com/flowaxy/desktop-kit) |

## `04` Стек

**Сервер:** Node.js 22 · TypeScript · MariaDB · **Веб:** Svelte 5 · SvelteKit · Vite · **Мобільні:** Kotlin · Jetpack Compose · Material 3 ·
**Десктоп:** Tauri 2 · Rust · **CMS:** PHP 8 · **Безпека:** OAuth 2.0 + PKCE · OpenID Connect · підпис релізів ed25519

<br>

<p align="center">
  <sub>© 2026 Flowaxy Digital Studio · <a href="https://flowaxy.com">flowaxy.com</a></sub>
</p>
