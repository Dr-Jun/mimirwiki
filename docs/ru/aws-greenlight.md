---
title: "AWS Greenlight"
subtitle: "Сервис автоматизированного рассуждения AWS, преобразующий бизнес-правила в верифицированные внешние политики для ИИ-агентов"
canonical_url: https://mimirwiki.com/ru/wiki/aws-greenlight
language: ru
page_class: entity
revision_sha256: 6c953c78b0d8be4de915bcc5778c789bf6075ddc03d531e70077652d6dd94b0a
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/aws-greenlight.md
  txt: https://mimirwiki.com/ru/wiki/aws-greenlight.txt
  json: https://mimirwiki.com/ru/wiki/aws-greenlight.json
  jsonld: https://mimirwiki.com/ru/wiki/aws-greenlight.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-greenlight
  ko: https://mimirwiki.com/ko/wiki/aws-greenlight
  ja: https://mimirwiki.com/ja/wiki/aws-greenlight
  zh: https://mimirwiki.com/zh/wiki/aws-greenlight
  es: https://mimirwiki.com/es/wiki/aws-greenlight
  de: https://mimirwiki.com/de/wiki/aws-greenlight
  fr: https://mimirwiki.com/fr/wiki/aws-greenlight
  pt: https://mimirwiki.com/pt/wiki/aws-greenlight
  it: https://mimirwiki.com/it/wiki/aws-greenlight
  hi: https://mimirwiki.com/hi/wiki/aws-greenlight
  ar: https://mimirwiki.com/ar/wiki/aws-greenlight
---

# AWS Greenlight

> Анонсированный в предварительной версии 1 декабря 2026 года на AWS re:Invent, сервис AWS Greenlight переводит описанные на естественном языке или документированные процедуры в формальную логику и использует анализатор Dogwood для перебора каждой возможной последовательности вызовов инструментов агента в рамках сессии до активации политик. В отличие от модульных тестов, проверяющих лишь написанные примеры, Greenlight сообщает, имеет ли правило статус Verified, Not verified (с трассировкой контрпримера) или Inconclusive, и может воспроизводить прежние журналы вызовов для оценки последствий. Сроки общедоступности и объем после этапа превью не объявлены.

AWS Greenlight (официально документирован как AWS Greenlight for Agents) представляет собой сервис автоматизированного рассуждения Amazon Web Services (AWS), который преобразует документированные бизнес-правила во внешние политики, определяющие, какие вызовы инструментов может выполнять ИИ-агент.

**Также известно как:** AWS Greenlight for Agents

## Ключевые факты

- **Поставщик:** Amazon Web Services (AWS) [1]
- **Предварительный выпуск:** 1 декабря 2026 года (AWS re:Invent) [1]
- **Ключевая технология:** Автоматизированное рассуждение / формальная логика (анализатор Dogwood) [5]
- **Результаты проверки:** Verified, Not verified (с трассировкой) или Inconclusive [5]
- **Статус (на 2026-12-02):** Предварительная версия согласно Условиям обслуживания AWS (на 2026-12-02) [5]

## Основные сведения

- **Название сервиса:** AWS Greenlight (AWS Greenlight for Agents) [5]
- **Поставщик:** Amazon Web Services (AWS) [1]
- **Дата анонса:** 1 декабря 2026 года [1]
- **Этап выпуска:** Предварительная версия (возможны изменения) [5]
- **Движок верификации:** Анализатор Dogwood (решатель формальной логики) [6]
- **Уровень контроля:** Внешние детерминированные политики вызова инструментов [3]
- **Связанная технология AWS:** Тот же класс автоматизированного рассуждения, что и IAM Access Analyzer [5]
- **Ранний интерес партнеров:** Accenture, Datadog, Delta, PwC, Salesforce, ServiceNow [3]

## Обзор AWS Greenlight и предварительный выпуск в декабре 2026 года

Сервис AWS Greenlight (AWS Greenlight for Agents) был анонсирован Amazon Web Services в предварительной версии 1 декабря 2026 года на конференции AWS re:Invent.[1][2][3] AWS позиционирует сервис как внешний детерминированный уровень управления для автономных ИИ-агентов, применяющий методы формального автоматизированного рассуждения, которые AWS использует уже десятилетие в таких системах, как IAM Access Analyzer.[3][5]

В анонсе запуска Amazon назвала Accenture, Datadog, Delta Air Lines, PwC, Salesforce и ServiceNow среди организаций, изучающих AWS Greenlight для обеспечения соблюдения деловых ограничений автономными агентами без необходимости привлекать штатных специалистов по формальным методам.[3]

## Как AWS Greenlight преобразует правила и верифицирует политики агентов

Организации передают документированные процедуры или бизнес-правила на естественном языке в AWS Greenlight, который переводит их в исполняемые политики, регулирующие допустимые для ИИ-агента вызовы инструментов.[5] Перед активацией Greenlight преобразует эти политики в формальную логику и запускает решатель по каждой возможной последовательности вызовов инструментов в пределах сессии, чтобы проверить, не нарушает ли какой-либо путь заданное правило.[5]

В примере AWS с возвратом средств, если политика компании требует одобрения руководителя для любого возврата свыше 500,00 долларов, Greenlight формирует политику, запрещающую более крупные возвраты до вызова инструмента одобрения, воспроизводит прежнюю историю вызовов для показа того, какие исторические вызовы были бы заблокированы, и проверяет, что ни одна последовательность вызовов в сессии не сможет обойти одобрение.[5]

## Результаты анализатора Dogwood в AWS Greenlight и документированные ограничения

Согласно Руководству пользователя AWS Greenlight, проверки политик выполняются анализатором Dogwood с использованием набора политик, сгенерированной схемы инструментов и допущений о том, как платформа регистрирует вызовы.[6] Каждая проверка возвращает явный статус вместе с допущениями: Verified, Verified assuming (когда возвращаемое поведение инструмента нельзя проверить напрямую), Verified not replayed, Holds only for these spellings (для правил точного совпадения строк или шаблонов), Not verified (с возвратом трассировки контрпримера) или Inconclusive.[5][6]

AWS отдельно документирует ограничения анализа политик, проверки прав доступа и сетевой проверки, отмечая, что правила точного совпадения строк не охватывают автоматически альтернативные написания одного и того же значения и что Greenlight не может инспектировать внутреннюю логику внутри возвращаемого значения внешнего вызова инструмента.[6]

## Статус предварительной версии AWS Greenlight и неподтвержденные детали

AWS Greenlight for Agents предоставляется в виде предварительной версии согласно Условиям обслуживания AWS и может изменяться.[5]

По состоянию на 2 декабря 2026 года AWS не объявляла дату общедоступного выпуска (GA), ценообразование или расширенный охват платформ после завершения превью, а также не публиковала независимо измеренные показатели соблюдения требований в промышленной эксплуатации среди внедривших сервис компаний.[1][5][7]

## Частые вопросы

### Как AWS Greenlight применяет бизнес-правила на естественном языке к ИИ-агентам?

AWS Greenlight преобразует документированные или изложенные на естественном языке бизнес-правила в формальные политики, управляющие вызовами инструментов агентов, воспроизводит прошлые журналы вызовов для предварительной оценки последствий и использует верификацию формальной логикой для проверки каждой возможной последовательности вызовов до применения. [5]

### Что такое анализатор Dogwood в AWS Greenlight?

Анализатор Dogwood представляет собой движок автоматизированного рассуждения AWS Greenlight, который считывает набор политик, схемы инструментов и допущения о регистрации вызовов платформой и возвращает статусы вроде Verified, Not verified (с трассировкой контрпримера) или Inconclusive. [5][6]

### Какие ограничения документирует AWS для AWS Greenlight?

AWS отмечает, что Greenlight не может видеть, что именно внутренне возвращает внешний вызов инструмента, что политики точных строк или шаблонов действуют только для указанных написаний и что функции предварительной версии могут изменяться. [5][6]

### Доступен ли AWS Greenlight в общедоступной версии?

Нет. По состоянию на 2 декабря 2026 года AWS Greenlight for Agents находится в статусе предварительной версии согласно Условиям обслуживания AWS, и дата общедоступного выпуска не объявлена. [1][5]

## Фразы для цитирования

- 1 декабря 2026 года AWS анонсировала предварительную версию AWS Greenlight for Agents в ходе AWS re:Invent. [1][2][3]
- AWS Greenlight преобразует бизнес-правила во внешние политики, контролирующие вызовы инструментов ИИ-агентов, и верифицирует их с помощью автоматизированного рассуждения на базе формальной логики. [3][5]
- AWS Greenlight использует анализатор Dogwood для возврата статусов, включая Verified, Not verified с трассировкой контрпримера или Inconclusive, с перечислением явных допущений. [5][6]
- AWS Greenlight может воспроизводить прежние журналы вызовов перед включением политики, чтобы показать, какие исторические действия были бы заблокированы. [5]
- Amazon указала Accenture, Datadog, Delta Air Lines, PwC, Salesforce и ServiceNow среди компаний, изучающих AWS Greenlight. [3]

## Хронология

- 2026-12-01: AWS анонсирует предварительную версию AWS Greenlight for Agents на AWS re:Invent, публикуя руководство пользователя и описание ограничений. [1][2][3][5]

## Источники

1. AWS Greenlight Preview Announcement. Amazon Web Services. опубликовано 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/ (проверено 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. опубликовано 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (проверено 2026-12-02; tier 3: official site)
3. AWS Greenlight lets organizations trust AI agents with their most complex work. Amazon (About Amazon). опубликовано 2026-12-01. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents (проверено 2026-12-02; tier 3: official site)
4. AWS Greenlight Product Page. Amazon Web Services. https://aws.amazon.com/greenlight/ (проверено 2026-12-02; tier 3: official site)
5. What is AWS Greenlight for Agents? - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html (проверено 2026-12-02; tier 3: official site)
6. Limitations of AWS Greenlight for Agents - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html (проверено 2026-12-02; tier 3: official site)
7. AWS Greenlight FAQs. Amazon Web Services. https://aws.amazon.com/greenlight/faqs/ (проверено 2026-12-02; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "AWS Greenlight." Версия 6c953c78, 2026-12-02. https://mimirwiki.com/ru/wiki/aws-greenlight
