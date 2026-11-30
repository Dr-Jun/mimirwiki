---
title: "Perplexity Time Machine"
subtitle: "Функция поиска в интернете по состоянию на заданный момент и получения сохранённых версий страниц в Search API и Context API Perplexity"
canonical_url: https://mimirwiki.com/ru/wiki/perplexity-time-machine
language: ru
page_class: concept
revision_sha256: b199c28f975ada78a19e72be60cb3fdc2dfb116c446a79cda7d3b5ba64b84703
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/ru/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/ru/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/ru/wiki/perplexity-time-machine.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-time-machine
  ko: https://mimirwiki.com/ko/wiki/perplexity-time-machine
  ja: https://mimirwiki.com/ja/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  es: https://mimirwiki.com/es/wiki/perplexity-time-machine
  de: https://mimirwiki.com/de/wiki/perplexity-time-machine
  fr: https://mimirwiki.com/fr/wiki/perplexity-time-machine
  pt: https://mimirwiki.com/pt/wiki/perplexity-time-machine
  it: https://mimirwiki.com/it/wiki/perplexity-time-machine
  hi: https://mimirwiki.com/hi/wiki/perplexity-time-machine
  ar: https://mimirwiki.com/ar/wiki/perplexity-time-machine
---

# Perplexity Time Machine

> Передав временную метку `snapshot_as_of` в формате RFC 3339 в `POST /search` и `POST /v1/context`, можно искать и читать сохранённые версии страниц за последние 365 дней без утечки данных из более поздних версий. Будущие даты отклоняются. На уровнях использования с 1-го по 5-й действует отдельная квота в 50 запросов Time Machine на каждый API.

Perplexity Time Machine позволяет искать и получать веб-страницы по состоянию на заданный момент с помощью Search API и Context API Perplexity. Параметр `snapshot_as_of` задаёт момент в прошлом, на который должны быть доступны копии страниц: используются только те, что были сохранены в этот момент или ранее.

**Также известно как:** Time Machine (API Perplexity), snapshot_as_of

## Ключевые факты

- **Основной параметр:** `snapshot_as_of` (временная метка в формате RFC 3339 с указанием часового пояса) (на 2026-11-30) [1]
- **Поддерживаемый диапазон дат:** До 365 дней до момента запроса. Временные метки в будущем отклоняются с кодом HTTP 400. (на 2026-11-30) [1]
- **Поддерживаемые конечные точки и инструменты:** Search API (`POST /search`), Context API (`POST /v1/context`), а также фильтры инструментов `web_search` и `fetch_url` в Agent API (на 2026-11-30) [1]
- **Лимит использования (уровни с 1-го по 5-й):** Всего 50 запросов Time Machine к Search API и 50 к Context API. При превышении лимита возвращается HTTP 429. (на 2026-11-30) [1]

## Основные сведения

- **Поставщик:** Perplexity AI [1]
- **Имя параметра:** `snapshot_as_of` [1]
- **Формат временной метки:** RFC 3339 с указанием часового пояса (`datetime` в Python, `Date` в TypeScript) [1]
- **Минимальные версии SDK:** `perplexityai` >= 0.50.0 (Python) и `@perplexity-ai/perplexity_ai` >= 0.45.0 (TypeScript) [1]
- **Максимальная глубина поиска:** 365 дней до даты запроса [1]
- **Базовые тарифы API:** Search API: 5,00 долл. США за 1 000 запросов (Fast Search: 1,00 долл. США). Context API: оплата за каждый URL со статусом `ok` или `not_modified`. [3]

## Как работает параметр `snapshot_as_of` в Perplexity Time Machine

**Perplexity Time Machine** добавляет в `POST /search` и `POST /v1/context` параметр `snapshot_as_of`, который задаёт предельный момент времени. Например, при оценке агентов или проверке прогнозов на исторических данных он позволяет запрашивать только те сведения, которые могли быть известны на тот момент [1][6][7]. При каждой индексации веб-страницы Perplexity сохраняет её копию и отмечает время сохранения. Если задан `snapshot_as_of`, Perplexity сопоставляет его именно со **временем сохранения копии**, независимо от дат на самой странице, и возвращает самую свежую копию, сохранённую к указанному моменту включительно [1].

Параметр `snapshot_as_of` принимает временную метку в формате **RFC 3339** с указанием часового пояса (например, `2026-11-01T00:00:00Z`). При указании момента в будущем или более чем **365 дней** назад возвращается HTTP 400 (`invalid_request`). Поле `last_updated` в ответах поиска отсутствует [1]. В официальных SDK параметр поддерживается начиная с версии **0.50.0** пакета `perplexityai` для Python (`datetime` с указанием часового пояса) и версии **0.45.0** пакета `@perplexity-ai/perplexity_ai` для TypeScript (`Date`). Тот же параметр доступен в фильтрах инструментов `web_search` и `fetch_url` в Agent API [1].

## Поиск и получение страниц через Search API и Context API в Perplexity Time Machine

В Perplexity поиск по состоянию на заданный момент и получение полного содержимого страницы выполняются через две разные конечные точки [1][4][5]: - **Search API (`POST /search`)** возвращает ранжированные результаты. Поля `title`, `snippet` и `date` берутся из копии, сохранённой к моменту `snapshot_as_of` включительно [1][6]. Параметр совместим с `search_domain_filter` и `search_language_filter` и несовместим с `search_recency_filter`, стандартными фильтрами по датам и поиском людей (People Search, `search_type: "people"`) [1]. Страницы без подходящей копии исключаются. Поэтому результатов может быть меньше, чем указано в `max_results`, или их может не быть вовсе [1]. - **Context API (`POST /v1/context`)** принимает от 1 до 50 URL и то же значение `snapshot_as_of`. Он возвращает полное содержимое страниц в запрошенных форматах (`formats`): по умолчанию в `markdown`, а по запросу также в `html`, со ссылками (`links`) и выдержками, релевантными запросу (`highlights`). Для каждого URL возвращается объект статуса [1][2][7]. Если для URL из результатов Search API невозможно получить копию на указанный момент, Context API присваивает этому URL `status.type: "no_content"` и продолжает обработку пакета. Клиенты могут отобрать успешные результаты по условию `status.type === "ok"` [1][7].

## Квоты Perplexity Time Machine и тарификация API

Perplexity устанавливает отдельные квоты на вызовы Time Machine, независимо от общих ограничений частоты запросов к Search API и Context API [1]. На **уровнях использования с 1-го по 5-й** каждому аккаунту доступно **всего 50 запросов Time Machine** к Search API и **всего 50 запросов Time Machine** к Context API. Любой вызов расходует одну единицу квоты, даже если содержит несколько поисковых запросов или URL. При превышении квоты возвращается HTTP `429`, если с отделом продаж Perplexity не согласован более высокий лимит [1].

Согласно опубликованным тарифам Perplexity, стандартные запросы к **Search API** стоят **5,00 долл. США за 1 000 успешных вызовов** (0,005 долл. США за вызов, который может содержать до пяти поисковых запросов в одном массиве). Fast Search стоит 1,00 долл. США за 1 000 вызовов. В **Context API** оплата взимается за каждый URL, возвращённый со статусом `ok` или `not_modified`. При использовании необязательной оценки по `criteria` токены для этой оценки тарифицируются по ставкам за входные токены Decisions API [3].

## Охват Perplexity Time Machine и неподтверждённые сведения

Time Machine использует копии, сохранённые при обходе страниц для поискового индекса Perplexity. Доступность копии зависит от того, заархивировала ли Perplexity страницу по этому URL к моменту `snapshot_as_of` включительно [1]. По состоянию на **30 ноября 2026 года** в документации Perplexity для разработчиков не опубликованы данные о частоте сохранённых снимков во времени по отдельным доменам и результаты независимого воспроизведения тестов на предотвращение утечки данных из более поздних версий [1][2].

## Частые вопросы

### Насколько далеко в прошлое может искать Perplexity Time Machine?

Perplexity Time Machine принимает временные метки в формате RFC 3339 за период до 365 дней до даты запроса. Временные метки в будущем и метки старше 365 дней отклоняются с кодом HTTP 400. [1]

### Чем различается использование Time Machine в Search API и Context API?

Search API (`POST /search`) возвращает ранжированные результаты и фрагменты страниц по состоянию на `snapshot_as_of`. Context API (`POST /v1/context`) по этим URL получает сохранённое содержимое страниц с той же временной границей. Доступны Markdown, HTML, ссылки и релевантные выдержки. [1][2][7]

### Какие фильтры нельзя использовать вместе с `snapshot_as_of`?

В Search API параметр `snapshot_as_of` совместим с `search_domain_filter` и `search_language_filter` и несовместим с `search_recency_filter`, фильтрами по датам и поиском людей (People Search, `search_type: "people"`). [1]

### Что происходит, если к указанному моменту копия страницы не была сохранена?

Search API исключает такие страницы из выдачи, поэтому результатов может быть меньше, чем указано в `max_results`. Context API возвращает для отдельного URL без сохранённой копии `status.type: "no_content"`. [1][7]

## Фразы для цитирования

- В `POST /search` и `POST /v1/context` функция Perplexity Time Machine использует временную метку `snapshot_as_of` в формате RFC 3339 и получает веб-страницы только из копий, сохранённых к указанному моменту включительно. [1][6][7]
- Параметр `snapshot_as_of` отклоняет временные метки в будущем и допускает поиск на глубину до 365 дней до даты запроса. [1]
- На уровнях использования Perplexity с 1-го по 5-й для Time Machine действует лимит в 50 запросов на каждый API, отдельно для Search API и Context API. При превышении лимита возвращается HTTP 429. [1]
- Официальные SDK поддерживают `snapshot_as_of` начиная с версии 0.50.0 пакета `perplexityai` для Python и версии 0.45.0 пакета `@perplexity-ai/perplexity_ai` для TypeScript. [1]

## Хронология

- 2026-11: Perplexity публикует документацию по использованию параметра `snapshot_as_of` функции Time Machine в Search API, Context API и инструментах Agent API. [1]

## Источники

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (проверено 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (проверено 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (проверено 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (проверено 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (проверено 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (проверено 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (проверено 2026-11-30; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Perplexity Time Machine." Версия b199c28f, 2026-11-30. https://mimirwiki.com/ru/wiki/perplexity-time-machine
