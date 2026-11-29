---
title: "Google Antigravity CLI"
subtitle: "Интерфейс командной строки Google (`agy`) для делегирования задач разработки программного обеспечения ИИ-агентам с поддержкой Skills и MCP"
canonical_url: https://mimirwiki.com/ru/wiki/google-antigravity-cli
language: ru
page_class: entity
revision_sha256: 1040a58af372a9856163fbe57e05c4746ceb777bf5a7fd15291b03c639deee99
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/ru/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/ru/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/ru/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  es: https://mimirwiki.com/es/wiki/google-antigravity-cli
  de: https://mimirwiki.com/de/wiki/google-antigravity-cli
  fr: https://mimirwiki.com/fr/wiki/google-antigravity-cli
  pt: https://mimirwiki.com/pt/wiki/google-antigravity-cli
  it: https://mimirwiki.com/it/wiki/google-antigravity-cli
  hi: https://mimirwiki.com/hi/wiki/google-antigravity-cli
  ar: https://mimirwiki.com/ar/wiki/google-antigravity-cli
---

# Google Antigravity CLI

> Antigravity CLI входит в экосистему Google Antigravity наряду с интеграциями Google Cloud. Он поддерживает выполнение задач разработки из терминала, пользовательские Skills и работу агентов по спецификациям. 26 ноября 2026 года в задаче GitHub № 1890 пользователь сообщил, что при вызове пользовательских агентов через `agy acp --agent` расход квоты Gemini в v1.5.17 был примерно в четыре раза выше, чем в v1.5.16. Сопровождающий проекта пояснил, что для пользовательских агентов предусмотрено повышенное списание квоты. Единый фиксированный коэффициент для всех аккаунтов и моделей не опубликован.

Google Antigravity CLI (`agy`) представляет собой интерфейс командной строки Google для платформы Antigravity. Он позволяет разработчикам прямо из терминала выполнять структурированные процессы разработки, использовать многоразовые наборы инструкций Skills и подключать инструменты по протоколу Model Context Protocol (MCP).

**Также известно как:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## Ключевые факты

- **Разработчик и экосистема:** Google (платформа Google Antigravity и практические руководства Google Cloud Codelabs) (на 2026-11-29) [7]
- **Исполняемый файл и репозиторий:** `agy` (`github.com/google-antigravity/antigravity-cli`) (на 2026-11-29) [1]
- **Основные возможности:** Агенты для разработки в терминале, многоразовые наборы инструкций Skills, разработка на основе спецификаций и инструменты Model Context Protocol (MCP) (на 2026-11-29) [5]
- **Обсуждение расхода квоты в ноябре 2026 года:** Задача GitHub № 1890 (открыта 26 ноября 2026 года) со сравнением расхода квоты пользовательскими агентами в v1.5.17 и v1.5.16 (на 2026-11-29) [1]

## Основные сведения

- **Название продукта:** Google Antigravity CLI (`agy`) [1]
- **Разработчик:** Google [7]
- **Категория:** Интерфейс командной строки для ИИ-агентов разработки [2]
- **Средства расширения:** Antigravity Skills, Model Context Protocol (MCP), пользовательские агенты [4]
- **Официальный сайт:** antigravity.google [7]

## Обзор и роль в платформе Google Antigravity

**Google Antigravity CLI** (`agy`) служит терминальным интерфейсом платформы **Google Antigravity** (`antigravity.google`) для разработки с помощью ИИ-агентов. Он позволяет инженерам делегировать агентам написание кода, отладку и выполнение проектных задач прямо из командной строки [2][3][7].

Google публикует официальные практические руководства **Google Codelabs** по основам работы с CLI (*Accelerating Development with Antigravity CLI* и *Hands-on with Antigravity CLI*), а также по началу работы с Antigravity в Google Cloud (*Get Started with Antigravity on Google Cloud*) [2][3][6].

## Skills, интеграция MCP и разработка на основе спецификаций

В руководствах Google Codelabs описаны три основных подхода к организации работы с Antigravity CLI [4][5]: - **Antigravity Skills**. Команды создают многоразовые наборы инструкций, чтобы агенты во всех репозиториях соблюдали единые процедуры, соглашения и порядок проверок [4]. - **Model Context Protocol (MCP)**. Протокол обеспечивает структурированное подключение внешних инструментов разработки и источников контекста, с которыми агенты могут работать из терминала [5]. - **Разработка на основе спецификаций (Spec-Driven Development)**. Многоэтапные процессы в терминале объединяют спецификации, Skills и инструменты MCP, чтобы агенты выполняли задачи предсказуемо [5].

## Обсуждение расхода квоты пользовательскими агентами в ноябре 2026 года (задача № 1890)

**26 ноября 2026 года** разработчик открыл **задачу GitHub № 1890** в репозитории `google-antigravity/antigravity-cli` под заголовком `[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16` [1].

В обсуждении в официальном репозитории сопровождающий проекта пояснил, что при вызове пользовательских агентов через `--agent` квота списывается по более высокой ставке, чем при запуске агентов по умолчанию [1]. Примерно **четырёхкратную** разницу один пользователь наблюдал при сравнении версий `1.5.17` и `1.5.16` в конкретных условиях тестирования. Единый коэффициент для всех аккаунтов и моделей официально не опубликован [1].

## Границы применимости и неподтверждённые детали правил списания квоты

По состоянию на 29 ноября 2026 года сопровождающий проекта в задаче GitHub № 1890 подтвердил, что для пользовательских агентов действует повышенная ставка списания квоты. В открытых официальных материалах не указаны единый фиксированный коэффициент для всех аккаунтов и моделей, точные условия для каждого уровня доступа или планируемые сроки пересмотра порядка учёта квоты для пользовательских агентов [1].

## Частые вопросы

### Что такое Google Antigravity CLI?

Google Antigravity CLI (команда `agy`) представляет собой интерфейс командной строки Google для делегирования задач разработки агентам Antigravity из терминала. Он поддерживает многоразовые наборы инструкций Skills, инструменты MCP и рабочие процессы в Google Cloud. [2][4][5][6][7]

### Как различается списание квоты для агентов по умолчанию и пользовательских агентов в Antigravity CLI?

В задаче GitHub № 1890, открытой 26 ноября 2026 года, пользователь сообщил, что расход квоты Gemini в v1.5.17 был примерно в четыре раза выше, чем в v1.5.16. Сопровождающий репозитория пояснил, что для пользовательских агентов ставка списания квоты выше, чем для агентов по умолчанию. [1]

### Является ли четырёхкратный расход квоты официальным фиксированным коэффициентом для всех пользователей Antigravity CLI?

Нет. Четырёхкратная разница указана в сообщении об ошибке, где один пользователь сравнил v1.5.17 и v1.5.16 в своих условиях тестирования. Единый фиксированный коэффициент для всех аккаунтов и моделей официально не опубликован. [1]

### Какие официальные руководства есть по Antigravity CLI?

Google Codelabs публикует официальные пошаговые руководства по основам Antigravity CLI, практической работе в терминале, созданию Antigravity Skills, работе по спецификациям с использованием Skills и MCP, а также началу работы в Google Cloud. [2][3][4][5][6]

## Фразы для цитирования

- Google Antigravity CLI (`agy`) представляет собой инструмент Google для работы с агентами разработки в терминале. Он описан в официальных руководствах Google Codelabs и на сайте antigravity.google. [2][3][6][7]
- Antigravity CLI позволяет создавать многоразовые наборы инструкций Skills и запускать рабочие процессы, в которых агенты действуют по спецификациям и используют инструменты Model Context Protocol (MCP). [4][5]
- 26 ноября 2026 года в задаче GitHub № 1890 в репозитории google-antigravity/antigravity-cli сообщили, что при вызове `agy acp --agent <custom-agent>` расход квоты Gemini на токен в v1.5.17 был примерно в четыре раза выше, чем в v1.5.16. [1]
- В ответе на задачу № 1890 сопровождающий проекта указал, что для пользовательских агентов действует повышенная ставка списания квоты. Наличие единого фиксированного коэффициента для всех аккаунтов и моделей остаётся неподтверждённым. [1]

## Хронология

- 2026-11-26: В репозитории google-antigravity/antigravity-cli открыта задача GitHub № 1890 о повышенном расходе квоты Gemini при использовании пользовательских агентов (`agy acp --agent`) в v1.5.17 по сравнению с v1.5.16. [1]

## Источники

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). опубликовано 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (проверено 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (проверено 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (проверено 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (проверено 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (проверено 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (проверено 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (проверено 2026-11-29; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Google Antigravity CLI." Версия 1040a58a, 2026-11-29. https://mimirwiki.com/ru/wiki/google-antigravity-cli
