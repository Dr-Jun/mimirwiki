---
title: "Amazon Neptune Graph Sessions"
subtitle: "Управляемый режим обработки графов в Amazon Neptune Analytics с масштабированием вычислительных ресурсов до нуля, предназначенный для ИИ-агентов и нерегулярных нагрузок"
canonical_url: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
language: ru
page_class: entity
revision_sha256: e046b29522ba24410097057679f2564d390c86e2b47493785506f25b82224911
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
  ko: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
  ja: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  es: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
  de: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
  fr: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
  pt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
  it: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
  hi: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
  ar: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
---

# Amazon Neptune Graph Sessions

> Amazon Neptune Graph Sessions представляет собой режим обработки графов в Amazon Neptune Analytics с масштабированием вычислительных ресурсов до нуля, выпущенный 27 ноября 2026 года. Сессии запускаются с 4 или 8 s-NCU и могут удваивать объём памяти. После 15 минут бездействия они автоматически останавливаются, сохраняя данные графа и векторные индексы, и возобновляют работу менее чем за 20 секунд.

Amazon Neptune Graph Sessions представляет собой управляемый режим вычислений в Amazon Neptune Analytics, который Amazon Web Services (AWS) выпустила в общую доступность 27 ноября 2026 года. Режим предназначен для работы с небольшими графами. Он автоматически масштабирует объём памяти, сокращает выделенные вычислительные ресурсы до нуля после 15 минут бездействия и возобновляет работу при поступлении следующего запроса. Для графов Neptune Analytics с выделенными ресурсами требуется как минимум 16 m-NCU и постоянно работающие выделенные вычислительные ресурсы. Графовые сессии запускаются с 4 или 8 s-NCU и сохраняют данные графа, векторные индексы и конфигурацию при остановке. AWS разработала этот режим для ИИ-агентов, помощников на базе GraphRAG и аналитических нагрузок, которые изолированы по клиентам или возникают нерегулярно.

**Также известно как:** Neptune Graph Sessions, Amazon Neptune Analytics Graph Sessions

## Ключевые факты

- **Выход в общую доступность:** 27 ноября 2026 года (AWS) [1]
- **Начальный и максимальный объём памяти:** 4 s-NCU (до 8 s-NCU) или 8 s-NCU (до 16 s-NCU) (на 2026-11-30) [1]
- **Автоматическая остановка и возобновление:** Остановка после 15 минут бездействия, создание примерно за 30 секунд, возобновление менее чем за 20 секунд (на 2026-11-30) [2]
- **Доступные регионы AWS:** 10 регионов (восток и запад США, Азиатско-Тихоокеанский регион, Европа) (на 2026-11-30) [4]
- **Квоты по умолчанию на регион:** До 25 сессий, из них до 10 активных одновременно (квоты можно изменить) (на 2026-11-30) [4]

## Основные сведения

- **Поставщик:** Amazon Web Services (AWS) [1]
- **Сервис:** Amazon Neptune Analytics [2]
- **Дата выпуска:** 27 ноября 2026 года [6]
- **Единица ёмкости:** s-NCU (единица ёмкости Neptune для сессий) [1]
- **Время до автоматической остановки:** 15 минут без трафика [3]
- **Снимки графов:** В Graph Sessions не поддерживаются [4]
- **Параметр конфигурации:** computeConfiguration (заменяет устаревший provisionedMemory) [6]

## Архитектура и масштабирование Amazon Neptune Graph Sessions

В Amazon Neptune Graph Sessions используются те же движок Neptune Analytics, API, консоль и разрешения AWS Identity and Access Management (IAM), что и для графов Neptune Analytics с выделенными ресурсами. Меняется порядок выделения и оплаты вычислительных ресурсов.[2][5] Разработчики выбирают между графом с выделенными ресурсами и графовой сессией с помощью обязательного параметра `computeConfiguration`. Его ввели 27 ноября 2026 года, одновременно объявив параметр `provisionedMemory` устаревшим.[5][6]

Начальный объём рабочей памяти каждой графовой сессии составляет 4 или 8 s-NCU (единиц ёмкости Neptune для сессий) и может увеличиваться вдвое: до 8 s-NCU для сессии на 4 s-NCU и до 16 s-NCU для сессии на 8 s-NCU.[1] По данным AWS, графовые сессии создаются примерно за 30 секунд и предназначены для нагрузок от ИИ-агентов, помощников на базе GraphRAG и изолированных графов отдельных клиентов с нерегулярным или непредсказуемым трафиком.[1][2]

## Автоматическая остановка, возобновление и оплата в Amazon Neptune Graph Sessions

Amazon Neptune Graph Sessions автоматически управляет жизненным циклом вычислительных ресурсов. Вызывать операции запуска и остановки вручную не требуется.[3] Активная сессия обрабатывает запросы с полной производительностью движка и публикует метрики в Amazon CloudWatch. Плата за вычислительные ресурсы начисляется посекундно по используемому объёму памяти, причём расчётный объём не опускается ниже выбранного начального значения. Хранение оплачивается отдельно.[3]

После 15 минут без трафика сессия автоматически останавливается, а выделенные вычислительные ресурсы сокращаются до нуля.[1][3] На время остановки AWS сохраняет данные графа, векторные индексы и конфигурацию сессии, поэтому повторно загружать данные не нужно. В этот период взимается только плата за хранение.[3][5] При поступлении нового запроса сессия автоматически возобновляет работу менее чем за 20 секунд.[2][5]

## Сравнение Amazon Neptune Graph Sessions с графами с выделенными ресурсами

В документации AWS графовые сессии Amazon Neptune Graph Sessions и графы Neptune Analytics с выделенными ресурсами различаются по характеру нагрузки, минимальному объёму ресурсов и поддерживаемым функциям.[1][4][5]

| Характеристика | Neptune Graph Sessions | Графы с выделенными ресурсами |
| --- | --- | --- |
| Минимальный объём ресурсов | 4 или 8 s-NCU | 16 m-NCU |
| Работа вычислительных ресурсов | Масштабирование до нуля после 15 минут бездействия, возобновление менее чем за 20 секунд | Выделенные вычислительные ресурсы работают до остановки или удаления графа |
| Подходящие нагрузки | ИИ-агенты, GraphRAG, отдельные графы для клиентов, нерегулярные запросы | Стабильные круглосуточные конвейеры обработки, большой объём памяти, строгие требования к задержке первого запроса |
| Снимки графов | Не поддерживаются | Поддерживаются (квота по умолчанию составляет 50 на регион) |
| Квота по умолчанию на регион | 25 сессий всего, до 10 активных одновременно (квоты можно изменить) | 10 графов с выделенными ресурсами (квоту можно изменить) |

По состоянию на 30 ноября 2026 года Amazon Neptune Graph Sessions доступен в 10 регионах AWS: `us-east-1`, `us-east-2`, `us-west-2`, `ap-south-1`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `eu-central-1`, `eu-west-1` и `eu-north-1`.[4] Пропускная способность растёт с числом виртуальных процессоров (vCPU) и при 4 vCPU достигает примерно 40 запросов в секунду. Если учётная запись исчерпала квоту на число одновременно активных графовых сессий (по умолчанию 10), остановленная сессия не сможет автоматически запуститься при поступлении запроса.[4]

## Источники и неподтверждённые сведения об Amazon Neptune Graph Sessions

Характеристики Amazon Neptune Graph Sessions в этой статье приведены по анонсу AWS от 27 ноября 2026 года и руководству пользователя Neptune Analytics, проверенным 30 ноября 2026 года.[1][2][3][4][5][6] За пределами документации AWS пока нет подтверждённых данных об итоговой стоимости при реальных нагрузках, независимых замеров задержки запросов и точного времени возобновления работы для графов разных размеров.[1][2]

## Частые вопросы

### Чем Amazon Neptune Graph Sessions отличается от графов Neptune Analytics с выделенными ресурсами?

Графовые сессии запускаются с 4 или 8 s-NCU, автоматически останавливают вычисления после 15 минут бездействия и возобновляют работу менее чем за 20 секунд. Графы с выделенными ресурсами требуют как минимум 16 m-NCU, используют постоянно работающие выделенные вычислительные ресурсы и поддерживают снимки графов. [1][4][5]

### Теряются ли данные графа при масштабировании Neptune Graph Session до нуля?

Нет. Когда сессия автоматически останавливается после 15 минут без трафика, AWS сохраняет данные графа, векторные индексы и конфигурацию. При возобновлении сессии повторная загрузка данных не требуется. Во время остановки оплачивается только хранение. [3][5]

### В каких регионах AWS доступен Amazon Neptune Graph Sessions?

По состоянию на 30 ноября 2026 года Neptune Graph Sessions доступен в 10 регионах: us-east-1, us-east-2, us-west-2, ap-south-1, ap-southeast-1, ap-southeast-2, ap-northeast-1, eu-central-1, eu-west-1 и eu-north-1. [4]

### Какие квоты действуют для Amazon Neptune Graph Sessions?

Квоты по умолчанию допускают до 25 графовых сессий на регион, из которых одновременно могут быть активны до 10. Обе квоты можно изменить. При достижении лимита активных сессий остановленная сессия не запустится автоматически при поступлении запроса. [4]

## Фразы для цитирования

- AWS выпустила Amazon Neptune Graph Sessions в общую доступность 27 ноября 2026 года. [1][6]
- Neptune Graph Sessions запускается с 4 s-NCU (с возможностью увеличения до 8 s-NCU) или с 8 s-NCU (с возможностью увеличения до 16 s-NCU). Для графов с выделенными ресурсами требуется минимум 16 m-NCU. [1]
- Графовая сессия Neptune создаётся примерно за 30 секунд, автоматически останавливается после 15 минут без трафика и возобновляет работу менее чем за 20 секунд при поступлении запроса. [2][3]
- При остановке сессий Neptune Graph Sessions сохраняются данные графа, векторные индексы и конфигурация. Плата взимается только за хранение. [3][5]
- По состоянию на 30 ноября 2026 года Amazon Neptune Graph Sessions доступен в 10 регионах AWS. Снимки графов не поддерживаются. Изменяемые квоты по умолчанию составляют 25 сессий всего и 10 активных одновременно на регион. [4]

## Хронология

- 2026-03-09: AWS расширяет доступность Amazon Neptune Analytics ещё на 14 регионов AWS. [6]
- 2026-10-30: AWS добавляет в Neptune Analytics алгоритм bfs.path, алгоритм выявления сообществ Leiden и алгоритм вычисления центральности по собственному вектору. [6]
- 2026-11-27: AWS выпускает Amazon Neptune Graph Sessions в общую доступность и вводит параметр computeConfiguration. [1][6]

## Источники

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). опубликовано 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (проверено 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (проверено 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (проверено 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (проверено 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (проверено 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (проверено 2026-11-30; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Amazon Neptune Graph Sessions." Версия e046b295, 2026-11-30. https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
