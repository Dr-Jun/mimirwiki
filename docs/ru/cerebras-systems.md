---
title: "Cerebras Systems"
subtitle: "Американская компания, разрабатывающая процессоры размером с целую полупроводниковую пластину и системы инференса ИИ"
canonical_url: https://mimirwiki.com/ru/wiki/cerebras-systems
language: ru
page_class: entity
revision_sha256: 6a3937afca7afaff7e668dd8a118f439852dfc2313a8a256751e7feee65e9326
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/cerebras-systems.md
  txt: https://mimirwiki.com/ru/wiki/cerebras-systems.txt
  json: https://mimirwiki.com/ru/wiki/cerebras-systems.json
  jsonld: https://mimirwiki.com/ru/wiki/cerebras-systems.jsonld
translations:
  en: https://mimirwiki.com/wiki/cerebras-systems
  ko: https://mimirwiki.com/ko/wiki/cerebras-systems
  ja: https://mimirwiki.com/ja/wiki/cerebras-systems
  zh: https://mimirwiki.com/zh/wiki/cerebras-systems
  es: https://mimirwiki.com/es/wiki/cerebras-systems
  de: https://mimirwiki.com/de/wiki/cerebras-systems
  fr: https://mimirwiki.com/fr/wiki/cerebras-systems
  pt: https://mimirwiki.com/pt/wiki/cerebras-systems
  it: https://mimirwiki.com/it/wiki/cerebras-systems
  hi: https://mimirwiki.com/hi/wiki/cerebras-systems
  ar: https://mimirwiki.com/ar/wiki/cerebras-systems
---

# Cerebras Systems

> Cerebras Systems (NASDAQ: CBRS)  -  компания из Саннивейла, штат Калифорния, разрабатывающая процессоры Wafer-Scale Engine и системы CS-3 для ИИ. 1 декабря 2026 года Cerebras и NVIDIA объявили о многолетнем сотрудничестве: стойки NVIDIA GB300 NVL72 обрабатывают входные запросы, системы Cerebras CS-3 генерируют токены, а NVIDIA Dynamo координирует оба этапа.

Cerebras Systems (NASDAQ: CBRS)  -  американская компания со штаб-квартирой в Саннивейле, штат Калифорния. Она разрабатывает чипы для искусственного интеллекта размером с целую полупроводниковую пластину под названием Wafer-Scale Engine (WSE), а также вычислительные системы масштаба серверной стойки. Эти системы предназначены для обучения нейронных сетей и инференса с малой задержкой, в том числе для раздельного инференса, при котором обработка входного запроса и генерация токенов выполняются отдельно. 1 декабря 2026 года Cerebras Systems и NVIDIA объявили о многолетнем сотрудничестве, в рамках которого ускоренные вычислительные системы NVIDIA и программное обеспечение Dynamo будут использоваться совместно с системами Cerebras для инференса в приложениях с ИИ-агентами.

**Также известно как:** Cerebras, CBRS

## Ключевые факты

- **Штаб-квартира:** Саннивейл, штат Калифорния, США [5]
- **Биржевой тикер:** NASDAQ: CBRS (на 2026-12-01) [1]
- **Основной процессор:** Wafer-Scale Engine (WSE-3) (на 2026-12-03) [6]
- **Сотрудничество с NVIDIA:** Объявлено 1 декабря 2026 года (на 2026-12-01) [1]

## Основные сведения

- **Название компании:** Cerebras Systems [1]
- **Биржевой тикер:** NASDAQ: CBRS (на 2026-12-01) [1]
- **Адрес штаб-квартиры:** 1237 E. Arques Ave, Саннивейл, штат Калифорния [5]
- **Сооснователь и технический директор:** Шон Ли (Sean Lie) (на 2026-12-01) [1]
- **Текущая система:** CS-3 (WSE-3) (на 2026-12-03) [6]
- **Системы в плане на 2027 год:** CS-4 и CS-5 (на 2026-12-01) [1]
- **Компоненты кластера:** CS-X, MemoryX, SwarmX [6]
- **Ключевое партнёрское ПО:** NVIDIA Dynamo (для раздельного инференса) (на 2026-12-01) [1]

## Архитектура процессоров размером с пластину и устройство кластеров Cerebras Systems

Cerebras Systems строит вычислительные кластеры для ИИ на базе процессоров Wafer-Scale Engine (WSE), установленных в стоечных узлах серии CS.[6] Согласно документации Cerebras для разработчиков, в системе CS-3 используется процессор WSE-3 с новой архитектурой набора команд и большей шириной SIMD (Single Instruction, Multiple Data, одна команда для нескольких элементов данных). По сравнению с CS-2 число ядер увеличено на 20%, а пропускная способность каналов ввода и вывода  -  на 30%.[6]

Кластер Cerebras Wafer-Scale Cluster объединяет вычислительные узлы серии CS, технологию MemoryX для хранения и потоковой передачи весов модели, технологию SwarmX для соединения нескольких узлов CS, серверы предварительной обработки входных данных и серверы управления.[6] Архитектура позволяет масштабировать обучение и инференс нейронных сетей на большое число ядер без традиционного разделения данных между областями памяти разных графических процессоров (GPU).[6]

## Подход Cerebras Systems к раздельному инференсу

В техническом блоге от 17 ноября 2026 года Cerebras Systems представила раздельный инференс (disaggregated inference), при котором два этапа работы модели ИИ выполняются на оборудовании разных типов.[4] На этапе обработки входного запроса (prefill) модель принимает входные данные и формирует промежуточное состояние. На этапе генерации ответа (decode) модель последовательно выдаёт выходные токены.[4]

По данным Cerebras Systems, использование графических процессоров (GPU) для обработки входных запросов и систем Cerebras для генерации токенов позволяет увеличить объём выдачи токенов на мегаватт в центрах обработки данных с ограниченной доступной мощностью, сохраняя скорость генерации систем Cerebras.[4] Cerebras сообщила, что внедрение раздельного инференса в рабочей среде Cerebras Inference Cloud позволило выдавать в пять раз больше токенов на мегаватт при той же скорости генерации. Компания отметила, что наблюдаемый прирост производительности зависит от рабочей нагрузки, конфигурации, даты испытаний и протестированных моделей.[4][5]

## Многолетнее сотрудничество Cerebras Systems и NVIDIA

1 декабря 2026 года Cerebras Systems и NVIDIA совместно объявили о многолетнем стратегическом сотрудничестве, направленном на ускорение инференса для ИИ-агентов с помощью раздельной архитектуры.[1][2] Вице-президент NVIDIA Иэн Бак (Ian Buck) также рассказал о сотрудничестве в своём выступлении на GTC в Вашингтоне, округ Колумбия, 1 декабря 2026 года. Он отметил, что программное обеспечение NVIDIA Dynamo распределяет задачи инференса между системами NVIDIA и Cerebras.[3]

В рамках первого объявленного компаниями внедрения системы NVIDIA GB300 NVL72 масштаба серверной стойки обрабатывают входные запросы (prefill), а системы Cerebras CS-3 генерируют токены (decode). NVIDIA Dynamo координирует оба этапа и передаёт состояние в виде пар «ключ  -  значение» (KV) между узлами кластера.[1][2] Сооснователь и технический директор Cerebras Шон Ли отметил, что модели с функцией рассуждения генерируют больше токенов, а агенты переносят между шагами более объёмный контекст, поэтому раздельный инференс на оборудовании разных типов подходит для сервисов на базе ИИ-агентов.[1]

## Планы Cerebras Systems на 2027 год и ход внедрения

1 декабря 2026 года Cerebras Systems и NVIDIA сообщили, что совместное решение для раздельного инференса станет доступно в Cerebras Cloud в 2026 году и что его внедрение в центрах обработки данных клиентов уже началось.[1][2] План на 2027 год предусматривает совместное использование систем NVIDIA Vera Rubin NVL72 с готовящимися к выпуску Cerebras CS-4 и CS-5. Обе компании также изучают возможность применения NVIDIA NVLink Fusion и открытой архитектуры NVIDIA MGX для систем масштаба серверной стойки.[1][2]

По состоянию на 3 декабря 2026 года в публичных заявлениях Cerebras Systems и NVIDIA не приводились точные даты установки у клиентов, цены, масштабы внедрения или результаты независимых сравнительных испытаний конфигурации, объединяющей GB300 NVL72 и CS-3.[1][2][5]

## Частые вопросы

### Что выпускает Cerebras Systems?

Cerebras Systems выпускает процессоры для ИИ размером с целую полупроводниковую пластину под названием Wafer-Scale Engine (WSE), готовые вычислительные системы, такие как CS-3, и компоненты кластерной инфраструктуры MemoryX и SwarmX для обучения и инференса моделей ИИ. [6]

### Как устроен раздельный инференс в совместном решении Cerebras и NVIDIA?

Обработка запроса к модели делится на два этапа, которые выполняются на разном оборудовании. Системы NVIDIA GB300 NVL72 обрабатывают входной запрос (prefill), а Cerebras CS-3 генерируют выходные токены (decode). Оба этапа координирует программное обеспечение NVIDIA Dynamo. [1][4]

### Что входит в совместный план Cerebras и NVIDIA на 2027 год?

План на 2027 год включает совместное использование NVIDIA Vera Rubin NVL72 с системами Cerebras CS-4 и CS-5, а также изучение возможности применения NVIDIA NVLink Fusion и открытой архитектуры NVIDIA MGX для систем масштаба серверной стойки. [1][2]

### Началось ли внедрение совместного решения Cerebras и NVIDIA?

1 декабря 2026 года обе компании сообщили, что внедрение в центрах обработки данных клиентов уже началось и что решение станет доступно в Cerebras Cloud в течение 2026 года. Конкретные даты установки и цены компании не раскрыли. [1][2]

## Фразы для цитирования

- Штаб-квартира Cerebras Systems (NASDAQ: CBRS) находится по адресу 1237 E. Arques Ave в Саннивейле, штат Калифорния. [1][5]
- В системе Cerebras CS-3 используется процессор WSE-3. По сравнению с CS-2 число ядер увеличено на 20%, а пропускная способность каналов ввода и вывода  -  на 30%. [6]
- 17 ноября 2026 года Cerebras сообщила, что её рабочая конфигурация для раздельного инференса обеспечила выдачу в пять раз большего числа токенов на мегаватт. [4]
- 1 декабря 2026 года Cerebras Systems и NVIDIA объявили о многолетнем сотрудничестве, в рамках которого NVIDIA GB300 NVL72 обрабатывает входные запросы (prefill), Cerebras CS-3 генерирует токены (decode), а NVIDIA Dynamo координирует оба этапа. [1][2]
- Совместный план Cerebras и NVIDIA на 2027 год предусматривает использование NVIDIA Vera Rubin NVL72 вместе с системами Cerebras CS-4 и CS-5. [1][2]

## Хронология

- 2026-11-17: Cerebras публикует статью о раздельном инференсе, в которой описывает рабочую конфигурацию с обработкой входных запросов на графических процессорах и генерацией токенов на системах Cerebras. [4]
- 2026-12-01: Cerebras Systems и NVIDIA объявляют о многолетнем сотрудничестве в области раздельного инференса для ИИ-агентов с использованием GB300 NVL72, CS-3 и NVIDIA Dynamo. [1][2][3]

## Источники

1. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. Cerebras Systems. опубликовано 2026-12-01. https://www.cerebras.ai/press-release/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (проверено 2026-12-03; tier 3: official site)
2. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. NVIDIA Newsroom. опубликовано 2026-12-01. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (проверено 2026-12-03; tier 3: official site)
3. NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit. NVIDIA Blog. опубликовано 2026-12-01. https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/ (проверено 2026-12-03; tier 3: official site)
4. Cerebras Launches Disaggregated Inference. Cerebras Systems. опубликовано 2026-11-17. https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference (проверено 2026-12-03; tier 3: official site)
5. Cerebras Official Website. Cerebras Systems. https://www.cerebras.ai/ (проверено 2026-12-03; tier 3: official site)
6. Cerebras Wafer-Scale Cluster - Cerebras Developer Documentation. Cerebras Systems. https://training-api.cerebras.ai/en/latest/wsc/Concepts/how-cerebras-works.html (проверено 2026-12-03; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Cerebras Systems." Версия 6a3937af, 2026-12-03. https://mimirwiki.com/ru/wiki/cerebras-systems
