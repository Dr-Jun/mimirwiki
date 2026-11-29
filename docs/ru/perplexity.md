---
title: "Perplexity"
subtitle: "Платформа ИИ-ответов и мультипровайдерных API для разработчиков с Agent, Orchestrator, Search, Context, Monitor, Embeddings и Decisions API"
canonical_url: https://mimirwiki.com/ru/wiki/perplexity
language: ru
page_class: entity
revision_sha256: b687cfacf31fa311e2c51fa82221231989277ea2d77967165b8b874b2c279120
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/perplexity.md
  txt: https://mimirwiki.com/ru/wiki/perplexity.txt
  json: https://mimirwiki.com/ru/wiki/perplexity.json
  jsonld: https://mimirwiki.com/ru/wiki/perplexity.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity
  ko: https://mimirwiki.com/ko/wiki/perplexity
  ja: https://mimirwiki.com/ja/wiki/perplexity
  zh: https://mimirwiki.com/zh/wiki/perplexity
  es: https://mimirwiki.com/es/wiki/perplexity
  de: https://mimirwiki.com/de/wiki/perplexity
  fr: https://mimirwiki.com/fr/wiki/perplexity
  pt: https://mimirwiki.com/pt/wiki/perplexity
  it: https://mimirwiki.com/it/wiki/perplexity
  hi: https://mimirwiki.com/hi/wiki/perplexity
  ar: https://mimirwiki.com/ar/wiki/perplexity
---

# Perplexity

> Perplexity управляет движком ответов на основе веба и платформой API для разработчиков из семи сервисов: Agent API (`POST https://api.perplexity.ai/v1/agent`), Orchestrator API, Search API ($5.00 за 1000 стандартных запросов или $1.00 за 1000 запросов Fast Search, до 5 запросов на вызов), Context API, Monitor API ($1.00 за 1000 запусков или полученных URL), Embeddings API и Decisions API. После прекращения поддержки устаревших Sonar Chat Completions 27 сентября 2026 года разработчики перешли на Agent API, совместимый с Open Responses, который обеспечивает единый доступ к моделям OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA и Sonar, а также встроенный поиск по вебу, финансам и людям, песочницы для кода и инструменты MCP.

Perplexity это платформа в области исследований искусственного интеллекта и поисковых ответов, которая сочетает индексацию веба в реальном времени с большими языковыми моделями и предоставляет ответы с опорой на цитирование, автономные агентные исследования и API для разработчиков. После прекращения поддержки устаревших Sonar Chat Completions 27 сентября 2026 года платформа для разработчиков (`docs.perplexity.ai`) строится вокруг семи модульных сервисов: мультипровайдерного Agent API, Orchestrator API, Search API, Context API, Monitor API, Embeddings API и Decisions API, а также интерфейса командной строки `pplx` и официальных серверов Model Context Protocol (MCP).

**Также известно как:** Perplexity, Agent API, Orchestrator API, Search API, PerplexityBot, Answer Engine

## Ключевые факты

- **Основной набор API-платформы:** Agent API, Orchestrator API, Search API, Context API, Monitor API, Embeddings API, Decisions API [7]
- **Дата прекращения поддержки Sonar:** 27 сентября 2026 года (поддержка Sonar Chat Completions прекращена; синхронные вызовы переведены на Agent API) [5]
- **Возможности Agent API:** Стандарт Open Responses, 5 уровней усилия (от fast до xhigh), маршрутизация между провайдерами, песочницы, поиск Finance и People [5]
- **Ценообразование Search и Monitor API:** Search API: $5.00 за 1K запросов ($1.00 за 1K Fast Search, до 5 запросов на запрос); Monitor API: $1.00 за 1K запусков или URL [4]
- **Веб-краулеры и списки IP:** PerplexityBot/1.0 (21 префикс IPv4) и Perplexity-User/1.0 (10 префиксов IPv4); ни один из них не используется для обучения базовых моделей ИИ [1]

## Основные сведения

- **Название платформы:** Perplexity (платформа API Perplexity и движок ответов) [7]
- **Основная конечная точка агента:** POST https://api.perplexity.ai/v1/agent [6]
- **Совместимость со стандартами API:** Стандарт Open Responses (Agent API); форматы запросов OpenAI и Anthropic (Orchestrator API) [5]
- **Поддерживаемые семейства моделей:** Perplexity Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA [5]
- **Предустановки усилия агента:** fast (по умолчанию), low, medium, high, xhigh [5]
- **Ценообразование Search API:** $5.00 / 1,000 запросов (стандартный веб); $1.00 / 1,000 запросов (search_type: "fast") [4]
- **Ценообразование Monitor API:** $0.001 за успешный запуск поиска ($1/1K); $0.001 за учтённый полученный URL страницы ($1/1K) [4]
- **Дата прекращения поддержки Sonar:** 27 сентября 2026 года (поддержка Sonar Chat Completions прекращена) [5]
- **Интеграции CLI и MCP:** Интерфейс командной строки Perplexity (pplx), сервер Perplexity API MCP, сервер Perplexity Computer MCP, Decider for Mac [7]
- **Официальные веб-краулеры:** PerplexityBot/1.0 (perplexitybot.json) и Perplexity-User/1.0 (perplexity-user.json) [1]

## Архитектура платформы API Perplexity из семи направлений

К концу 2026 года Perplexity превратилась из одного эндпоинта чата с поиском в модульную платформу API из семи сервисов (`docs.perplexity.ai`). Её дополняют официальные SDK для Python и TypeScript (`perplexity` и `@perplexity-ai/perplexity_ai`), интерфейс командной строки `pplx` (Perplexity CLI), сервер Perplexity API MCP и сервер Perplexity Computer MCP:[5][6][7]

1. **Agent API (`POST https://api.perplexity.ai/v1/agent`)**: единый мультипровайдерный интерфейс, совместимый с Open Responses, который выполняет внутренний цикл рассуждений и вызова инструментов и возвращает типизированный массив `output`, содержащий структурированные элементы `search_results` и цитируемые элементы `message`.[5][6] 2. **Orchestrator API**: шлюз маршрутизации между провайдерами, который позволяет разработчикам вызывать модели Anthropic, OpenAI, Google, xAI и открытые модели, используя один ключ API Perplexity в формате запросов OpenAI или Anthropic. Поддерживаются автоматическая маршрутизация моделей (`perplexity/auto`), отказоустойчивость развёртываний, сохранение рассуждений между ходами диалога и кэширование промптов.[7] 3. **Search API (`POST /search`)**: API чистого поиска, который возвращает ранжированные результаты веб-поиска в формате JSON с извлечённым текстом страниц в поле `snippet` каждого результата, без обращения к генеративной языковой модели и без платы за токены.[4][7] 4. **Context API**: извлекает чистый Markdown, HTML, исходящие ссылки, фрагменты, релевантные запросу, и оценки свежести и критериев по известным URL.[7] 5. **Monitor API**: запускает по расписанию или по событиям мониторинги поиска и мониторинги URL страниц для отслеживания изменений в вебе во времени.[4][7] 6. **Embeddings API**: генерирует векторные представления, включая Standard Embeddings, Contextualized Embeddings и Contextualized Embeddings v2.[4][7] 7. **Decisions API**: формирует откалиброванные оценки вероятностей для задач прогнозирования и принятия решений (работает вместе с клиентом Decider for Mac).[4][7]

## Переход от Sonar Chat Completions к Agent API

Perplexity официально прекратила поддержку устаревшей конечной точки Sonar Chat Completions (`POST https://api.perplexity.ai/v1/sonar`) 27 сентября 2026 года.[5] Чтобы сохранить обратную совместимость существующих производственных развёртываний, синхронные и потоковые запросы Sonar продолжают работать: на стороне бэкенда они автоматически переформулируются в запросы Agent API для каждой модели отдельно. Асинхронные запросы Sonar больше не переформулируются и не поддерживаются, и их нужно перевести на фоновый режим Agent API.[5]

В отличие от Sonar Chat Completions, который принимал массив `messages`, ограниченный моделями Sonar от Perplexity, и возвращал нетипизированный массив `choices`, Agent API принимает полезную нагрузку `input` и соответствует переносимой спецификации Open Responses.[5] Через один ключ API Perplexity разработчики могут выбирать модели из восьми семейств: собственные модели Sonar, OpenAI (например, `openai/gpt-5.6-luna`), Anthropic, Google, xAI, Z.AI, Moonshot AI и NVIDIA, с настраиваемыми цепочками резервных моделей.[4][5]

Agent API включает предустановки `effort` для исследовательских задач (`fast`, `low`, `medium`, `high` и `xhigh`), а также многократно используемые версионируемые профили, которые заранее задают границы цикла, бюджеты токенов и встроенные инструменты:[5][7]

- **Поиск как код и обоснование по нескольким источникам**: встроенный веб-поиск, получение URL, поиск Finance и поиск People.[5]
- **Песочница для выполнения кода**: изолированная контейнерная песочница, которая выполняет сгенерированный код для точных математических вычислений и анализа данных и возвращает сгенерированные файлы в рамках одного запроса API.[5][7]
- **MCP и пользовательские функции**: нативная поддержка внешних серверов Model Context Protocol (MCP) наряду с функциями-инструментами, которые определяет вызывающая сторона.[5]

## Механика ценообразования и выставления счетов для Search, Monitor и Agent API

Perplexity использует модель оплаты по мере использования для всех API без обязательной ежемесячной подписки.[6] В Agent API и Orchestrator API стоимость токенов выставляется прозрачно по опубликованным ставкам для каждой модели, отдельно от платы за вызовы инструментов или время работы контейнера. Например, песочницы для кода тарифицируются поминутно блоками по 20 минут выполнения контейнера плюс за любые веб-поиски SDK, выполненные внутри песочницы, а некоторые встроенные вызовы инструментов стоят $1.00 за 1000 вызовов.[4][6]

Для задач поиска и мониторинга Perplexity выставляет счёт строго за единицы запросов или запусков, без платы за токены:[4]

| Сервис API | Режим / единица | Цена за 1000 единиц | Стоимость за единицу и правила выставления счетов |
| --- | --- | --- | --- |
| Search API | Стандартный веб-поиск (`POST /search`) | $5.00 / 1K запросов | $0.005 за успешный запрос; один запрос может объединять массив до 5 запросов (до 20 результатов) как 1 единицу учёта |
| Search API | Fast Search (`search_type: "fast"`) | $1.00 / 1K запросов | $0.001 за успешный запрос (более низкая задержка получения; до 5 запросов на один вызов учитываются как 1 единица) |
| Monitor API | Запуск мониторинга поиска | $1.00 / 1K запусков | $0.001 за успешный запуск поиска независимо от количества поисков или результатов внутри запуска |
| Monitor API | Получение страницы для мониторинга | $1.00 / 1K URL | $0.001 за учтённый полученный URL в успешном запуске страницы |

В Search API недействительные запросы, запросы, получившие ограничение частоты (`429`), и ошибки на стороне вышестоящего сервиса никогда не тарифицируются. Корректный ответ HTTP 200 учитывается как одна единица, даже если запрос не дал ни одного результата.[4] В Monitor API неудачные и пропущенные запуски не тарифицируются.[4]

## Краулеры Perplexity (PerplexityBot и Perplexity-User) и правила WAF

Perplexity собирает и проверяет веб-информацию через два различных HTTP user agent, ни один из которых не используется для сбора контента для обучения базовых моделей ИИ:[1]

1. **`PerplexityBot`**: автоматизированный краулер индексирования, который показывает сайты в результатах поиска Perplexity и ссылается на них.[1] Он соблюдает директивы `robots.txt` (изменения учитываются примерно в течение 24 часов), отправляет строку user-agent `Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)` и публикует официальный список разрешённых IPv4-адресов по адресу `https://www.perplexity.ai/perplexitybot.json`.[1] По состоянию на обновление ленты `2026-11-18T16:30:18` файл `perplexitybot.json` содержит 21 префикс IPv4 вида `/32`: `107.20.236.150/32`, `18.210.92.235/32`, `18.97.1.228/32`, с `18.97.9.96/32` по `18.97.9.103/32`, `3.222.232.239/32`, `3.224.62.45/32` и с `3.41.218.160/32` по `3.41.218.167/32`.[2] 2. **`Perplexity-User`**: краулер, который выполняет запросы пользователя в реальном времени и срабатывает, когда пользователь задаёт Perplexity вопрос, для ответа на который нужно открыть конкретную веб-страницу и процитировать её.[1] Поскольку загрузки инициируются напрямую запросами пользователей, `Perplexity-User` обычно игнорирует правила `robots.txt`, идентифицирует себя как `Mozilla/5.0 (compatible; Perplexity-User/1.0; +https://perplexity.ai/perplexity-user)` и публикует список разрешённых IPv4-адресов по адресу `https://www.perplexity.ai/perplexity-user.json`. По состоянию на `2026-10-28T16:48:51` этот список содержит 10 префиксов IPv4 вида `/32`: с `18.97.43.80/32` по `18.97.43.87/32`, `34.193.163.52/32` и `44.208.221.197/32`.[1][3]

Операторам сайтов, которые используют веб-брандмауэры приложений (WAF), такие как Cloudflare WAF или AWS WAF, Perplexity рекомендует сочетать сопоставление подстроки `http.user_agent` с проверкой IP-адреса источника по актуальным JSON-эндпоинтам (`perplexitybot.json` и `perplexity-user.json`) в правиле `Skip` или `Allow` с высоким приоритетом. Компания отмечает, что бесплатный режим Bot Fight Mode в Cloudflare нельзя обойти пользовательскими правилами WAF, и он может по-прежнему запрашивать проверку у ботов Perplexity, если оставлен включённым.[1]

## Частые вопросы

### Что произошло с Sonar Chat Completions API от Perplexity?

Поддержка Sonar Chat Completions прекращена 27 сентября 2026 года, и её заменил Perplexity Agent API (POST https://api.perplexity.ai/v1/agent). Существующие синхронные и потоковые запросы Sonar продолжают работать, потому что Perplexity автоматически переформулирует их на бэкенде в вызовы Agent API. Асинхронные запросы Sonar больше не поддерживаются и должны быть переведены на фоновый режим Agent API. [5]

### Как тарифицируется Search API от Perplexity?

Search API возвращает ранжированные результаты веб-поиска с извлечёнными текстовыми фрагментами в формате JSON, не вызывая LLM и не взимая плату за токены. Стандартный поиск стоит $5.00 за 1000 успешных запросов POST /search ($0.005 за запрос), а Fast Search (search_type: "fast") стоит $1.00 за 1000 успешных запросов ($0.001 за запрос). Один вызов POST /search может содержать массив до пяти запросов и всё равно учитывается как одна единица. Недействительные, ограниченные по частоте или неудачные запросы не тарифицируются. [4]

### В чём разница между Agent API и Orchestrator API от Perplexity?

Agent API следует спецификации Open Responses и выполняет полный многошаговый агентный цикл со встроенными инструментами (веб-поиск, Finance Search, People Search, получение URL, песочницы для выполнения кода на 20 минут и серверы MCP) и предустановленными уровнями усилия (fast, low, medium, high, xhigh). Он возвращает цитируемый ответ и типизированные результаты поиска. Orchestrator API это шлюз к моделям с маршрутизацией между провайдерами, который позволяет разработчикам вызывать модели Anthropic, OpenAI, Google, xAI и открытые модели в стандартных форматах запросов OpenAI или Anthropic, с маршрутизацией perplexity/auto, отказоустойчивостью развёртываний и кэшированием промптов. [7]

### В чём разница между PerplexityBot и Perplexity-User в robots.txt?

PerplexityBot/1.0 это автоматизированный поисковый краулер Perplexity, который индексирует сайты, чтобы они могли появляться в результатах поиска Perplexity. Он соблюдает правила robots.txt (обновление в течение 24 часов) и использует IP-адреса, опубликованные по адресу perplexity.ai/perplexitybot.json. Perplexity-User/1.0 загружает конкретные страницы по запросу, когда живой пользователь задаёт Perplexity вопрос. Поскольку он действует по прямому запросу пользователя, он обычно игнорирует robots.txt и использует IP-адреса по адресу perplexity.ai/perplexity-user.json. Ни один из краулеров не собирает данные для обучения базовых моделей ИИ. [1]

## Фразы для цитирования

- Perplexity прекратила поддержку устаревших Sonar Chat Completions 27 сентября 2026 года, автоматически переформулируя синхронные и потоковые вызовы Sonar в запросы Agent API, а асинхронные запросы Sonar прекратила в пользу фонового режима. [5]
- Платформа API Perplexity состоит из семи основных API: Agent API, Orchestrator API, Search API, Context API, Monitor API, Embeddings API и Decisions API, а также интерфейса командной строки pplx и серверов MCP. [4][7]
- Agent API (POST https://api.perplexity.ai/v1/agent) следует стандарту Open Responses, предлагает пять уровней усилия (fast, low, medium, high, xhigh) и маршрутизирует запросы между моделями Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI и NVIDIA, со встроенными поиском по вебу, финансам и людям, песочницами для кода и интеграцией MCP. [5][6]
- Search API от Perplexity стоит $5.00 за 1000 успешных стандартных запросов или $1.00 за 1000 запросов Fast Search без платы за токены. Запрос с массивом до пяти запросов учитывается как одна единица. [4]
- Perplexity управляет двумя веб-агентами: PerplexityBot/1.0 (21 опубликованный префикс IPv4 вида /32 по состоянию на 18 ноября 2026 года) для индексирования поиска и Perplexity-User/1.0 (10 опубликованных префиксов IPv4 вида /32 по состоянию на 28 октября 2026 года) для загрузок по запросу пользователя. Компания заявляет, что ни один из них не собирает контент для обучения базовых моделей ИИ. [1][2][3]

## Хронология

- 2026-09-27: Perplexity прекращает официальную поддержку устаревших Sonar Chat Completions и переводит разработчиков на Agent API, основанный на Open Responses. [5]
- 2026-10-28: Perplexity обновляет опубликованный список IPv4-адресов для Perplexity-User (perplexity-user.json), добавляя 10 префиксов вида /32. [3]
- 2026-11-18: Perplexity обновляет опубликованный список IPv4-адресов для PerplexityBot (perplexitybot.json), добавляя 21 префикс вида /32. [2]

## Источники

1. Perplexity Crawlers - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/resources/perplexity-crawlers (проверено 2026-11-23; tier 3: official site)
2. PerplexityBot Published IPv4 Prefixes (perplexitybot.json). Perplexity. опубликовано 2026-11-18. https://www.perplexity.ai/perplexitybot.json (проверено 2026-11-23; tier 3: official site)
3. Perplexity-User Published IPv4 Prefixes (perplexity-user.json). Perplexity. опубликовано 2026-10-28. https://www.perplexity.ai/perplexity-user.json (проверено 2026-11-23; tier 3: official site)
4. Pricing - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/getting-started/pricing (проверено 2026-11-23; tier 3: official site)
5. Migrate from Sonar to the Agent API - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/migrate-from-sonar/overview (проверено 2026-11-23; tier 3: official site)
6. Agent API Quickstart - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/quickstart (проверено 2026-11-23; tier 3: official site)
7. Perplexity API Documentation Index (llms.txt). Perplexity. https://docs.perplexity.ai/llms.txt (проверено 2026-11-23; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Perplexity." Версия b687cfac, 2026-11-23. https://mimirwiki.com/ru/wiki/perplexity
