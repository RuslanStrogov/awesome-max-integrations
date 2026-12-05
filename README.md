# Awesome MAX Integrations

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![MAX](https://img.shields.io/badge/MAX-messenger-6366F1)](https://max.ru)
[![Bot API](https://img.shields.io/badge/MAX-Bot%20API-6366F1)](https://dev.max.ru/docs-api)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E.svg)](LICENSE)

> Курируемый список интеграций для мессенджера **MAX** (max.ru): SDK и клиентские библиотеки, фреймворки для ботов, AI-агенты и мосты, алертинг, клиенты и инструменты разработчика.

MAX — российский мессенджер с официальным **Bot API** (`https://dev.max.ru/docs-api`). Ботов могут создавать только юридические лица, ИП и самозанятые (резиденты РФ) через [портал для партнёров](https://business.max.ru).

**Легенда:** ⭐ — звёзды GitHub на момент составления · 🏛️ — официальный · 🤖 — AI/агенты · 🔧 — инструменты · 📦 — пакет/библиотека · ⚠️ — архив/не поддерживается

_Актуально на 05.12.2026. Звёзды — снимок на эту дату._

---

## 📑 Содержание

- [🏛️ Официальные репозитории и документация](#-официальные-репозитории-и-документация)
- [📦 SDK и клиентские библиотеки](#-sdk-и-клиентские-библиотеки)
- [🧩 Фреймворки для ботов](#-фреймворки-для-ботов)
- [🤖 AI-агенты, мосты и MCP](#-ai-агенты-мосты-и-mcp)
- [🚨 Мониторинг и алертинг](#-мониторинг-и-алертинг)
- [💬 Клиенты и неофициальные приложения](#-клиенты-и-неофициальные-приложения)
- [🔧 Инструменты и схемы](#-инструменты-и-схемы)
- [🚀 Примеры и стартеры](#-примеры-и-стартеры)
- [🤝 Как контрибьютить](#-как-контрибьютить)

---

## 🏛️ Официальные репозитории и документация

- [dev.max.ru/docs-api](https://dev.max.ru/docs-api) — официальная документация MAX Bot API.
- [dev.max.ru/docs/chatbots/bots-create](https://dev.max.ru/docs/chatbots/bots-create) — создание и модерация бота.
- ⭐ 138 [max-messenger/max-bot-api-client-ts](https://github.com/max-messenger/max-bot-api-client-ts) — официальный TypeScript-клиент Bot API. 🏛️📦
- ⭐ 93 [max-messenger/max-bot-api-client-go](https://github.com/max-messenger/max-bot-api-client-go) — официальный Go-клиент Bot API. 🏛️📦
- ⭐ 72 [max-messenger/max-botapi-python](https://github.com/max-messenger/max-botapi-python) — официальная Python-библиотека для чат-ботов. 🏛️📦
- ⭐ 67 [max-messenger/max-ui](https://github.com/max-messenger/max-ui) — официальный набор UI-компонентов. 🏛️
- ⭐ 6 [max-messenger/max-agents-skill](https://github.com/max-messenger/max-agents-skill) — Agent Skill для MAX. 🏛️🤖
- ⭐ 5 [max-messenger/api-schema](https://github.com/max-messenger/api-schema) — машиночитаемая схема Bot API. 🏛️🔧
- ⭐ 2 [max-messenger/max-bot-example-todolist](https://github.com/max-messenger/max-bot-example-todolist) — эталонный бот-тудушка на Go. 🏛️🚀
- ⭐ 1 [max-messenger/demo-bot-go](https://github.com/max-messenger/demo-bot-go) — демо-бот на Go. 🏛️🚀

---

## 📦 SDK и клиентские библиотеки

### TypeScript / JavaScript
- ⭐ 138 [max-messenger/max-bot-api-client-ts](https://github.com/max-messenger/max-bot-api-client-ts) — официальный клиент. 🏛️
- ⭐ 3 [xTCry/max-io](https://github.com/xTCry/max-io) — типизированный фреймворк: контекст, middleware, polling, webhooks, клавиатуры, сессии, сцены, i18n.
- ⭐ 4 [RuslanStrogov/max-openclaw](https://github.com/RuslanStrogov/max-openclaw) — канал-плагин MAX для OpenClaw (TypeScript, npm-пакет `@ruslanstrogov/max-openclaw`). 🤖

### Python
- ⭐ 282 [MaxApiTeam/PyMax](https://github.com/MaxApiTeam/PyMax) — асинхронный враппер внутреннего API MAX Manager (userbot).
- ⭐ 228 [love-apples/maxapi](https://github.com/love-apples/maxapi) — библиотека для разработки чат-ботов.
- ⭐ 72 [max-messenger/max-botapi-python](https://github.com/max-messenger/max-botapi-python) — официальная библиотека. 🏛️
- ⭐ 61 [K1rL3s/maxo](https://github.com/K1rL3s/maxo) — асинхронный Python-фреймворк.
- ⭐ 42 [dpnspn/aiomax](https://github.com/dpnspn/aiomax) — асинхронный фреймворк. ⚠️ архив
- ⭐ 8 [RuslanStrogov/max-hermes](https://github.com/RuslanStrogov/max-hermes) — Python-мост MAX ↔ Hermes Agent (webhook, long polling, Docker, systemd). 🤖
- ⭐ 9 [RuslanStrogov/max-hermes-plugin](https://github.com/RuslanStrogov/max-hermes-plugin) — нативный плагин MAX для Hermes Agent: стикеры, кнопки, медиа, cron-доставка. 🤖

### Go
- ⭐ 236 [maxigo-web/maxigo-bot](https://github.com/maxigo-web/maxigo-bot) — фреймворк: router, middleware, context.
- ⭐ 203 [maxigo-web/maxigo-client](https://github.com/maxigo-web/maxigo-client) — идиоматичный HTTP-клиент без зависимостей.
- ⭐ 93 [max-messenger/max-bot-api-client-go](https://github.com/max-messenger/max-bot-api-client-go) — официальный клиент. 🏛️
- ⭐ 1 [demen1n/maxbot](https://github.com/demen1n/maxbot) — минималистичный Go-фреймворк.

### Java / Kotlin
- ⭐ 177 [max-messenger-client/max-bot-api-client-java](https://github.com/max-messenger-client/max-bot-api-client-java) — Java-клиент.
- ⭐ 14 [etsft/max-bot-api-java](https://github.com/etsft/max-bot-api-java) — Java 21 клиент.
- [emp-ai/max4j](https://github.com/emp-ai/max4j) — MAX messenger bot client.
- [inoagent702/MaxAPI](https://github.com/inoagent702/MaxAPI) — Kotlin-обёртка.

### PHP
- ⭐ 51 [BushlanovDev/max-bot-api-client-php](https://github.com/BushlanovDev/max-bot-api-client-php) — клиент Bot API.
- ⭐ 7 [mammothcoding/maxoxide_php](https://github.com/mammothcoding/maxoxide_php) — синхронная библиотека.
- ⭐ 2 [geekcodev/max-php-client](https://github.com/geekcodev/max-php-client) — framework-agnostic клиент.
- ⭐ 2 [NaggaDIM-DEV/laravel-max-bot](https://github.com/NaggaDIM-DEV/laravel-max-bot) — фреймворк для Laravel.
- [max-messenger-bot/max-bot-symfony-bundle](https://github.com/max-messenger-bot/max-bot-symfony-bundle) — Symfony bundle.
- [skeeks-cms/cms-communication-max](https://github.com/skeeks-cms/cms-communication-max) — драйвер для SkeekS CMS.

### C# / .NET
- ⭐ 27 [SaaSoft/max-bot-api-client-dotnet](https://github.com/SaaSoft/max-bot-api-client-dotnet) — интеграция для .NET.
- ⭐ 11 [AntipovVladimir/MaxBotApi](https://github.com/AntipovVladimir/MaxBotApi) — .NET-клиент.
- ⭐ 4 [Deskri/Max.BotClient](https://github.com/Deskri/Max.BotClient) — неофициальный SDK с DI-расширениями (.NET Standard 2.0 / .NET 10).

### Rust
- ⭐ 7 [mammothcoding/maxoxide](https://github.com/mammothcoding/maxoxide) — асинхронная библиотека.

### Прочие языки
- [konnko/max_bot_ex](https://github.com/konnko/max_bot_ex) — Elixir.
- [a13hander/gleam_max_bot](https://github.com/a13hander/gleam_max_bot) — Gleam.

---

## 🧩 Фреймворки для ботов

| Проект | Язык | Что даёт |
|---|---|---|
| [maxigo-web/maxigo-bot](https://github.com/maxigo-web/maxigo-bot) ⭐236 | Go | Router, middleware, контекст |
| [xTCry/max-io](https://github.com/xTCry/max-io) ⭐3 | TypeScript | Контекст, сцены, i18n, сессии |
| [K1rL3s/maxo](https://github.com/K1rL3s/maxo) ⭐61 | Python | Асинхронный фреймворк |
| [dpnspn/aiomax](https://github.com/dpnspn/aiomax) ⭐42 | Python | Async-фреймворк ⚠️ |
| [NaggaDIM-DEV/laravel-max-bot](https://github.com/NaggaDIM-DEV/laravel-max-bot) ⭐2 | PHP | Laravel-интеграция |
| [max-messenger-bot/max-bot-symfony-bundle](https://github.com/max-messenger-bot/max-bot-symfony-bundle) | PHP | Symfony bundle |
| [demen1n/maxbot](https://github.com/demen1n/maxbot) ⭐1 | Go | Минималистичный фреймворк |

---

## 🤖 AI-агенты, мосты и MCP

### Hermes Agent
- ⭐ 8 [RuslanStrogov/max-hermes](https://github.com/RuslanStrogov/max-hermes) — Python-мост между MAX Bot API и Hermes Agent. Webhook-сервер, long polling, Docker, systemd, вложения и upload API, редактирование/удаление сообщений, группа и каналы. Готовый `Dockerfile` и деплой на сервер.
- ⭐ 9 [RuslanStrogov/max-hermes-plugin](https://github.com/RuslanStrogov/max-hermes-plugin) — **нативный плагин** для Hermes Agent: webhook, команды, inline-клавиатуры, markdown, изображения и документы, нативные стикеры, доставка cron-уведомлений. Публикуется как Docker-образ `ghcr.io/ruslanstrogov/max-hermes-plugin`.

### OpenClaw
- ⭐ 12 [alexeyavdey/openclaw-max-messenger](https://github.com/alexeyavdey/openclaw-max-messenger) — канал-плагин MAX для OpenClaw.
- [MissiaL/openclaw-max-plus](https://github.com/MissiaL/openclaw-max-plus) — канал-плагин MAX для OpenClaw (long polling).
- [developerjeremylive/openclaw-max-bridge-etheroi](https://github.com/developerjeremylive/openclaw-max-bridge-etheroi) — мост OpenClaw ↔ MAX.
- ⭐ 4 [RuslanStrogov/max-openclaw](https://github.com/RuslanStrogov/max-openclaw) — нативный TypeScript-плагин канала MAX для OpenClaw с CI/CD и публикацией npm-пакета.

### Прочие AI-интеграции
- ⭐ 2 [sansmaster1982/clawbot-max-guide](https://github.com/sansmaster1982/clawbot-max-guide) — AI-секретарь: Bot API + User API + MCP.
- [Tim-arc/grafana-max-alerts](https://github.com/Tim-arc/grafana-max-alerts) ⭐2 — форвардинг алертов Grafana в MAX (маршрутизация, шаблоны, дедупликация).

### Мосты с другими мессенджерами
- [MilesUzbekus/tgmax-bridge](https://github.com/MilesUzbekus/tgmax-bridge) — Telegram ↔ MAX (Telethon + MAX Bot API).
- [AlekseyWrbw/max-alarm-channel](https://github.com/AlekseyWrbw/max-alarm-channel) — Telegram → MAX для каналов алертов.

---

## 🚨 Мониторинг и алертинг

- ⭐ 2 [Tim-arc/grafana-max-alerts](https://github.com/Tim-arc/grafana-max-alerts) — Grafana Alerting → MAX: routing, templates, dedup.
- [AlekseyWrbw/max-alarm-channel](https://github.com/AlekseyWrbw/max-alarm-channel) — Telegram → MAX alarm bridge.
- [adzercms/max-bot](https://github.com/adzercms/max-bot) — простой бот для уведомлений (PHP).

---

## 💬 Клиенты и неофициальные приложения

- ⭐ 700 [WhiteMAX-Mod/whitemaxmod](https://github.com/WhiteMAX-Mod/whitemaxmod) — мод MAX со сниженной сетевой активностью (Smali).
- ⭐ 160 [openmax-server/server](https://github.com/openmax-server/server) — открытый сервер для MAX (Python).
- ⭐ 121 [KometTeam/KometOld](https://github.com/KometTeam/KometOld) — мультифункциональный клиент на Dart. ⚠️ архив
- ⭐ 118 [Rise0x00/MIN-Safe-MAX](https://github.com/Rise0x00/MIN-Safe-MAX) — клиент без опасных разрешений и аналитики (Smali).
- ⭐ 107 [junioraww/maxplus](https://github.com/junioraww/maxplus) — неофициальный клиент для Android/iOS/Windows/Linux (Svelte).
- ⭐ 91 [dorofo/max-vibe](https://github.com/dorofo/max-vibe) — модифицированная версия MAX (Smali).
- ⭐ 62 [JohNick-Mods/max-mod-johnick](https://github.com/JohNick-Mods/max-mod-johnick) — мод с упором на приватность.

---

## 🔧 Инструменты и схемы

- ⭐ 67 [max-messenger/max-ui](https://github.com/max-messenger/max-ui) — UI-компоненты. 🏛️
- ⭐ 6 [max-messenger/max-agents-skill](https://github.com/max-messenger/max-agents-skill) — Agent Skill. 🏛️
- ⭐ 5 [max-messenger/api-schema](https://github.com/max-messenger/api-schema) — OpenAPI/схема API. 🏛️
- [max-messenger/max-message-template-go](https://github.com/max-messenger/max-message-template-go) — шаблоны сообщений (Go). 🏛️
- [max-messenger/gomaxpages](https://github.com/max-messenger/gomaxpages) — генератор страниц (Go). 🏛️
- [MaxApiDevs/MaxApiDevs](https://github.com/MaxApiDevs/MaxApiDevs) — материалы для разработки ботов.

---

## 🚀 Примеры и стартеры

- ⭐ 2 [max-messenger/max-bot-example-todolist](https://github.com/max-messenger/max-bot-example-todolist) — эталонный туду-бот (Go). 🏛️
- ⭐ 1 [max-messenger/demo-bot-go](https://github.com/max-messenger/demo-bot-go) — демо-бот с интерактивными сценариями. 🏛️
- [love-apples/max_bot](https://github.com/love-apples/max_bot) — пример бота на `maxapi`.
- [VedMusatov/max-messenger-bot](https://github.com/VedMusatov/max-messenger-bot) — простой Python-бот.
- [artemgalcev/max-bot](https://github.com/artemgalcev/max-bot) — бот с Supabase и AI (JavaScript).

---

## 🤝 Как контрибьютить

1. Форкните репозиторий и создайте ветку `feature/add-<project>`.
2. Добавьте проект в подходящий раздел в формате:
   `- ⭐ <stars> [owner/repo](https://github.com/owner/repo) — короткое описание.`
3. Проект должен быть **публичным**, иметь README и работать с MAX Bot API.
4. Откройте PR с описанием, что именно добавляете.

Не включаем: форки без изменений, заброшенные проекты без README, спам и закрытые исходники.

---

<p align="center">
  Сделано с ❤️ для экосистемы MAX · <a href="https://github.com/RuslanStrogov">Ruslan Strogov</a>
</p>
