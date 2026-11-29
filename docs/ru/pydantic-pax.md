---
title: "Pydantic Pax"
subtitle: "Модульный терминальный агент для программирования на основе плагинов, построенный на бета-версии SDK Pydantic AI Harness; запущен командой Pydantic 25 ноября 2026 года"
canonical_url: https://mimirwiki.com/ru/wiki/pydantic-pax
language: ru
page_class: entity
revision_sha256: fe1dc46e26d298d8625b240aff3f1174743a3e9ffd8fc32712f820f6ffe576b5
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/ru/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/ru/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/ru/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  es: https://mimirwiki.com/es/wiki/pydantic-pax
  de: https://mimirwiki.com/de/wiki/pydantic-pax
  fr: https://mimirwiki.com/fr/wiki/pydantic-pax
  pt: https://mimirwiki.com/pt/wiki/pydantic-pax
  it: https://mimirwiki.com/it/wiki/pydantic-pax
  hi: https://mimirwiki.com/hi/wiki/pydantic-pax
  ar: https://mimirwiki.com/ar/wiki/pydantic-pax
---

# Pydantic Pax

> Pydantic Pax (pydantic-ai-pax)  -  официальный терминальный агент для программирования, построенный на бета-версии SDK Pydantic AI Harness и выпущенный командой Pydantic 25 ноября 2026 года. Модульная архитектура на основе плагинов сочетает набор возможностей Coder и песочничные инструменты рабочего пространства с поддержкой собственных агентов Pydantic AI, серверов MCP, трассировки Logfire и переключаемых провайдеров моделей.

Pydantic Pax (распространяется как пакет Python pydantic-ai-pax)  -  официальный терминальный агент для программирования, разработанный командой Pydantic на основе бета-версии SDK Pydantic AI Harness (pydantic-ai-harness), анонсированного 25 ноября 2026 года. Построенный вокруг модульного терминального пользовательского интерфейса (TUI) с архитектурой на основе плагинов, Pax по умолчанию загружает набор возможностей Coder для локального редактирования файлов, поиска, выполнения команд оболочки и управления рабочим пространством, а песочницы, интеграции Model Context Protocol (MCP) и трассировку Logfire реализует как включаемые и отключаемые плагины. Разработчики также могут подключать собственных агентов Pydantic AI через флаг --agent, переключаться между любыми провайдерами моделей, поддерживаемыми Pydantic AI, прямо во время сессии, а также сохранять, возобновлять или ветвить терминальные сессии.

**Также известно как:** Pax, pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## Ключевые факты

- **Дата выпуска и статус SDK:** Анонс 25 ноября 2026 года; лежащий в основе SDK Pydantic AI Harness выпущен в статусе бета-версии (на 2026-11-25) [1]
- **Архитектура и библиотека возможностей:** Терминальный интерфейс на основе плагинов, построенный на pydantic-ai-harness (более 100 компонуемых возможностей) (на 2026-11-25) [3]
- **Управление рабочим пространством и плагинами:** Набор Coder (файлы, grep, оболочка), локальные или облачные песочницы (например, E2B, Modal), MCP и Logfire, которые включаются и отключаются через /plugins (на 2026-11-25) [2]
- **Требования к установке:** Python 3.11+, запуск через uvx pydantic-ai-pax или установка через uv tool install pydantic-ai-pax (на 2026-11-28) [7]

## Основные сведения

- **Разработчик:** Команда Pydantic [1]
- **Первый публичный выпуск:** 25 ноября 2026 года (вместе с бета-версией SDK Pydantic AI Harness) [1]
- **Пакеты:** pydantic-ai-pax (терминальный агент), pydantic-ai-harness (SDK) [5]
- **Требования к среде выполнения:** Python 3.11 или новее [7]
- **Модель расширяемости:** Модульная система /plugins и флаг --agent для подключения собственных агентов Pydantic AI [2]
- **Поддерживаемые песочницы и трассировка:** Локальные и облачные песочницы (E2B, Modal), серверы MCP, Pydantic Logfire [3]

## Как устроены выполнение в рабочем пространстве и система плагинов Pax

Вместо жёстко заданного цикла программирования Pax накладывает терминальный пользовательский интерфейс на SDK Pydantic AI Harness (pydantic-ai-harness), который предоставляет более 100 модульных возможностей, включая инструменты для файлов и оболочки, память, субагентов, защитные механизмы (guardrails), резервные варианты моделей и локальные или облачные песочницы, такие как E2B и Modal.[1][3][4] Внутри Pax каждая основная подсистема реализована как плагин, которым пользователь может управлять или который может заменить динамически через меню /plugins.[2][6][7]

| Уровень | Компонент | Рабочее поведение |
| --- | --- | --- |
| Рабочее пространство по умолчанию | Набор возможностей Coder | Обеспечивает редактирование файлов, grep/поиск, выполнение команд оболочки и управление контекстом для локальных репозиториев[4] |
| Система плагинов (/plugins) | Coder, песочницы, интеграции MCP, трассировка Logfire | Модульные плагины, которые можно включать и отключать во время работы; отключение Coder превращает Pax в обычный чат-клиент[2][7] |
| Внедрение пользовательского агента | Флаг --agent (например, module:agent) | Заменяет агента для программирования по умолчанию на собственного агента Pydantic AI внутри того же терминального интерфейса[1][2] |

## Переключение моделей и управление сессиями

Поскольку Pax построен непосредственно на Pydantic AI, он работает с любым провайдером моделей, поддерживаемым этим фреймворком, позволяет менять модель прямо во время разговора и настраивать резервные аккаунты на случай превышения лимитов запросов.[2] Терминальные сессии сохраняются автоматически, поэтому разработчики могут возобновлять предыдущую работу, выносить диалоги в фоновый режим, перематывать запросы и импортировать существующие сессии из таких инструментов, как Claude Code и Codex.[2]

## Установка через uv и примечание о названии в macOS

Pax требует Python 3.11 или новее и может быть запущен без постоянной установки командой uvx pydantic-ai-pax или установлен глобально командой uv tool install pydantic-ai-pax.[5][7] В документации и руководствах для разработчиков отмечается, что в macOS есть не связанная с ним встроенная утилита архивирования по пути /bin/pax, поэтому пользователям macOS следует вызывать pydantic-ai-pax напрямую или проверять порядок поиска в PATH.[7]

## Непроверенные стабильность и точность бенчмарков по состоянию на ноябрь 2026 года

По состоянию на 28 ноября 2026 года, поскольку лежащий в основе SDK Pydantic AI Harness находится в бета-версии, окончательная совместимость стабильного API и независимая проверка точности Pax на реальных бенчмарках программирования ещё не подтверждены.[1][6]

## Частые вопросы

### Как работают рабочие пространства и плагины в Pydantic Pax?

Pax работает на основе SDK Pydantic AI Harness и рассматривает инструменты рабочего пространства Coder по умолчанию (редактирование файлов, grep, оболочка), песочницы (например, E2B или Modal), серверы MCP и трассировку Logfire как модульные плагины, которые можно включать и отключать из меню /plugins. [2][3][4][7]

### Могут ли разработчики запускать собственных агентов Pydantic AI внутри Pax?

Да. Флаг --agent (например, --agent my_module:agent) загружает собственного агента Pydantic AI прямо в терминальный интерфейс Pax вместо плагина Coder по умолчанию. [1][2]

### Какова связь между Pax и Pydantic AI Harness?

Pydantic AI Harness (pydantic-ai-harness)  -  это бета-SDK для возможностей и инфраструктуры агентов с более чем 100 строительными блоками, а Pax (pydantic-ai-pax)  -  официальный терминальный агент для программирования, построенный на этом SDK. [1][3][5]

### Как установить или запустить Pydantic Pax?

При наличии Python 3.11+ и uv можно выполнить команду uvx pydantic-ai-pax напрямую или установить её командой uv tool install pydantic-ai-pax (на macOS использование pydantic-ai-pax позволяет избежать конфликта с /bin/pax). [7]

## Фразы для цитирования

- 25 ноября 2026 года команда Pydantic выпустила Pax (pydantic-ai-pax), терминальный агент для программирования, построенный на бета-версии SDK Pydantic AI Harness (pydantic-ai-harness). [1][5][6]
- Pydantic AI Harness предоставляет более 100 модульных возможностей, включая набор Coder, память, субагентов, защитные механизмы и локальные или облачные песочницы (E2B, Modal). [3][4]
- Pax управляет Coder, песочницами, интеграциями MCP и трассировкой Logfire как плагинами, которые можно включать и отключать во время работы через /plugins, а собственных агентов Pydantic AI подключает через --agent. [1][2][7]
- По состоянию на 28 ноября 2026 года совместимость стабильного SDK после бета-версии и независимые бенчмарки точности Pax на реальных задачах остаются непроверенными. [1][6]

## Хронология

- 2026-11-25: Команда Pydantic объявляет о Pax (pydantic-ai-pax) и выпускает SDK Pydantic AI Harness в статусе бета-версии. [1][6]

## Источники

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. опубликовано 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (проверено 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (проверено 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (проверено 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (проверено 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (проверено 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. опубликовано 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (проверено 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. опубликовано 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (проверено 2026-11-28; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Pydantic Pax." Версия fe1dc46e, 2026-11-28. https://mimirwiki.com/ru/wiki/pydantic-pax
