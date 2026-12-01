---
title: "AWS Transform"
subtitle: "Агентный сервис облачной миграции и непрерывной модернизации ПО от Amazon Web Services"
canonical_url: https://mimirwiki.com/ru/wiki/aws-transform
language: ru
page_class: entity
revision_sha256: a8b7e271e3e6cca872c3040168e1337c7671d2a7507bde6e2e220e588ac8de8a
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/aws-transform.md
  txt: https://mimirwiki.com/ru/wiki/aws-transform.txt
  json: https://mimirwiki.com/ru/wiki/aws-transform.json
  jsonld: https://mimirwiki.com/ru/wiki/aws-transform.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-transform
  ko: https://mimirwiki.com/ko/wiki/aws-transform
  ja: https://mimirwiki.com/ja/wiki/aws-transform
  zh: https://mimirwiki.com/zh/wiki/aws-transform
  es: https://mimirwiki.com/es/wiki/aws-transform
  de: https://mimirwiki.com/de/wiki/aws-transform
  fr: https://mimirwiki.com/fr/wiki/aws-transform
  pt: https://mimirwiki.com/pt/wiki/aws-transform
  it: https://mimirwiki.com/it/wiki/aws-transform
  hi: https://mimirwiki.com/hi/wiki/aws-transform
  ar: https://mimirwiki.com/ar/wiki/aws-transform
---

# AWS Transform

> AWS Transform - это сервис AWS для миграции устаревших рабочих нагрузок в облако, модернизации мейнфреймов и Windows, а также непрерывного устранения технического долга в репозиториях GitHub, GitLab и Bitbucket. Функция непрерывной модернизации стала общедоступной 3 августа 2026 года, а обновления re:Invent в ноябре 2026 года добавили ориентированную на приложения миграцию, привязку к событиям жизненного цикла AWS Health, предварительную версию агента сборки для мейнфреймов и поддержку Amazon EBS Adaptive Volumes (gp3a и io2a) 30 ноября 2026 года.

AWS Transform - это агентный сервис облачной миграции и модернизации программного обеспечения от Amazon Web Services (AWS), помогающий компаниям переносить устаревшие рабочие нагрузки из центров обработки данных, модернизировать мейнфрейм- и Windows-приложения, а также непрерывно анализировать и устранять технический долг в репозиториях кода. 15 июня 2026 года AWS представила предварительную версию функции непрерывной модернизации в AWS Transform, которая 3 августа 2026 года вышла в общедоступную эксплуатацию (GA) в поддерживаемых регионах AWS с интеграцией репозиториев GitHub, GitLab и Bitbucket. Накануне и во время конференции AWS re:Invent в ноябре 2026 года AWS расширила AWS Transform, добавив ориентированную на приложения миграцию на протяжении всего жизненного цикла, подключение через OAuth и интеграцию с событиями жизненного цикла AWS Health, предварительную версию агента сборки для модернизации мейнфреймов с поддержкой агентов программирования Model Context Protocol (MCP), а также поддержку Amazon EBS Adaptive Volumes для тестовых экземпляров миграции и экземпляров переключения.

**Также известно как:** Amazon Web Services Transform, Непрерывная модернизация AWS Transform

## Ключевые факты

- **Поставщик:** Amazon Web Services (AWS) [5]
- **Непрерывная модернизация:** Предварительная версия 15 июня 2026 г.; общедоступность 3 августа 2026 г. [5]
- **Поддерживаемые хостинги кода:** GitHub, GitLab и Bitbucket (с подключением через OAuth) (на 2026-12-01) [1]
- **Обновление от 29 нояб. 2026 г.:** Агент сборки для модернизации мейнфреймов (предварительная версия, совместимость с MCP) (на 2026-12-01) [2]
- **Обновление от 30 нояб. 2026 г.:** Amazon EBS Adaptive Volumes (gp3a, io2a) для тестирования и переключения (на 2026-12-01) [2]

## Основные сведения

- **Разработчик:** Amazon Web Services (AWS) [5]
- **Категория сервиса:** Облачная миграция и непрерывная модернизация кода [6]
- **Основные нагрузки:** Миграция ЦОД, мейнфреймы, Windows и корпоративные кодовые базы [6]
- **Коннекторы репозиториев:** Организации GitHub, группы GitLab, рабочие пространства Bitbucket [5]
- **Интерфейсы:** Веб-приложение, CLI, Kiro Power и MCP-совместимые агенты программирования [2]
- **Интеграция безопасности:** AWS Security Agent и запланированные события жизненного цикла (PLE) AWS Health [1]

## Возможности непрерывной модернизации AWS Transform

**AWS Transform** представил непрерывную модернизацию в предварительной версии 15 июня 2026 года и перевел ее в общедоступную эксплуатацию 3 августа 2026 года во всех регионах AWS, где поддерживается AWS Transform.[5][6] Эта функция подключается к организациям GitHub, группам GitLab и рабочим пространствам Bitbucket для выполнения анализа по запросу или по расписанию в корпоративных репозиториях на предмет технического долга, проблем безопасности (в интеграции с AWS Security Agent), агентной готовности, готовности к модернизации и пользовательских критериев.[5][6]

Когда доступно исправление, **AWS Transform** выполняет анализ и изменения кода внутри учетной записи AWS клиента и открывает pull-запросы или merge-запросы с проверенными обновлениями для проверки человеком.[5] В преддверии AWS re:Invent, 19 ноября 2026 года, AWS упростила подключение с помощью OAuth-соединений и автоматического создания ролей выполнения, объединила исправления в один pull-запрос на репозиторий, добавила пользовательские определения преобразований (навыки) и напрямую привязала запланированные события жизненного цикла (PLE) **AWS Health**, такие как уведомления об окончании поддержки сред выполнения AWS Lambda, к затронутому коду.[1]

## Ориентированная на приложения миграция и агент сборки для мейнфреймов в AWS Transform

19 ноября 2026 года AWS расширила **AWS Transform**, добавив ориентированную на приложения миграцию на протяжении всего жизненного цикла, что позволяет командам выявлять границы и зависимости приложений, планировать, переносить, проверять и отслеживать бизнес-приложения вместо изолированного управления отдельными серверами.[4]

29 ноября 2026 года **AWS Transform for mainframe** представил предварительную версию агента сборки для модернизации без дополнительной платы в поддерживаемых регионах.[2] На основе утвержденных требований и проверенной архитекторами архитектуры агент автоматизирует создание отдельной бизнес-функции или полностью модернизированного приложения, сохраняет сгенерированный код и отчет о покрытии требований в Amazon S3 и может запускаться из веб-приложения AWS Transform, Kiro, Claude Code, OpenAI Codex, Cursor или любого агента программирования с поддержкой Model Context Protocol (MCP).[2]

## Поддержка Amazon EBS Adaptive Volumes в AWS Transform

Согласно официальному журналу изменений **AWS Transform** от 30 ноября 2026 года, сервис AWS Transform for migrations получил поддержку **Amazon EBS Adaptive Volumes** для тестовых экземпляров миграции и экземпляров переключения.[2][3] Команды могут выбирать типы томов General Purpose SSD Adaptive (`gp3a`) или Provisioned IOPS SSD Adaptive (`io2a`) непосредственно в шаблонах запуска, чтобы оплата соответствовала фактически используемому хранилищу, а не выделенной емкости.[2]

В отраслевом обзоре AWS re:Invent 2026 от IT Pro этот выпуск был отмечен как часть более широкой программы AWS по корпоративной модернизации в ходе конференции.[7]

## Охват и неподтвержденные сведения об AWS Transform

Сроки выхода функций и технические подробности в этой статье об **AWS Transform** основаны на публикациях AWS DevOps Blog, выпусках AWS What's New, журнале изменений и истории документации руководства пользователя AWS Transform, а также на материалах IT Pro, проверенных по состоянию на 1 декабря 2026 года.[1][2][3][4][5][6][7] Индивидуальные результаты миграции клиентов, независимые показатели экономии затрат и сроки общедоступного выпуска предварительной версии агента сборки для модернизации мейнфреймов по состоянию на 1 декабря 2026 года остаются неподтвержденными.[2]

## Частые вопросы

### Какую часть миграции и управления техническим долгом может автоматизировать AWS Transform?

AWS Transform автоматизирует анализ технического долга, безопасности и готовности по всему репозиторию по запросу или по расписанию, формирует проверенные pull-запросы с исправлениями в учетной записи AWS клиента для проверки человеком, объединяет серверы в ориентированные на приложения рабочие процессы миграции и в предварительной версии создает модернизированный код мейнфрейма с отчетами о покрытии требований. [1][2][4][5]

### Когда непрерывная модернизация AWS Transform стала общедоступной?

AWS анонсировала непрерывную модернизацию в предварительной версии 15 июня 2026 года и перевела ее в общедоступную эксплуатацию 3 августа 2026 года во всех регионах AWS, где поддерживается AWS Transform. [5][6]

### Что было добавлено в AWS Transform 29 и 30 ноября 2026 года?

29 ноября 2026 года AWS Transform for mainframe добавил предварительную версию агента сборки для модернизации, работающего с веб-приложением, Kiro и MCP-совместимыми агентами программирования. 30 ноября 2026 года AWS Transform for migrations добавил поддержку Amazon EBS Adaptive Volumes (gp3a и io2a) для тестовых экземпляров и экземпляров переключения. [2]

### Какие платформы исходного кода и инструменты разработчика интегрируются с AWS Transform?

Непрерывная модернизация AWS Transform подключается к GitHub, GitLab и Bitbucket через OAuth. Разработчики также могут работать через веб-приложение AWS Transform, CLI, Kiro Power и MCP-совместимые агенты программирования. [1][2][5]

## Фразы для цитирования

- AWS представила непрерывную модернизацию в AWS Transform в предварительной версии 15 июня 2026 года и сделала ее общедоступной 3 августа 2026 года. [5][6]
- Непрерывная модернизация AWS Transform подключается к GitHub, GitLab и Bitbucket через OAuth и открывает pull- или merge-запросы с проверенными исправлениями, выполняемыми в учетной записи AWS клиента. [1][5]
- 19 ноября 2026 года AWS Transform добавил ориентированную на приложения миграцию на этапах обнаружения, планирования, переноса, проверки и отслеживания, а также интеграцию с запланированными событиями жизненного цикла AWS Health. [1][4]
- 29 ноября 2026 года AWS Transform for mainframe без дополнительной платы запустил предварительную версию агента сборки для модернизации, сохраняющего код и отчет о покрытии в Amazon S3. [2]
- Агент сборки для мейнфреймов AWS Transform может вызываться из веб-приложения AWS Transform, Kiro, Claude Code, OpenAI Codex, Cursor или любого MCP-совместимого агента программирования. [2]
- 30 ноября 2026 года AWS Transform for migrations добавил поддержку Amazon EBS Adaptive Volumes (gp3a и io2a) в шаблонах запуска для тестовых экземпляров и экземпляров переключения. [2]

## Хронология

- 2026-06-15: AWS анонсирует предварительную версию непрерывной модернизации в AWS Transform для автономного выявления и устранения технического долга. [6]
- 2026-08-03: Непрерывная модернизация AWS Transform становится общедоступной в поддерживаемых регионах AWS. [5]
- 2026-11-19: AWS представляет обновления к re:Invent 2026, включая ориентированную на приложения миграцию, подключение репозиториев через OAuth, пользовательские навыки и интеграцию событий жизненного цикла AWS Health. [1][4]
- 2026-11-29: AWS Transform for mainframe запускает предварительную версию агента сборки для модернизации с поддержкой MCP-совместимых агентов программирования. [2]
- 2026-11-30: AWS Transform for migrations добавляет поддержку Amazon EBS Adaptive Volumes (gp3a и io2a) для тестовых экземпляров и экземпляров переключения. [2]

## Источники

1. What's new in AWS Transform - continuous modernization for re:Invent 2026. AWS DevOps & Developer Productivity Blog. опубликовано 2026-11-19. https://aws.amazon.com/blogs/devops/whats-new-in-aws-transform-continuous-modernization-for-reinvent-2026/ (проверено 2026-12-01; tier 3: official site)
2. Change log - AWS Transform. AWS Documentation. опубликовано 2026-11-30. https://docs.aws.amazon.com/transform/latest/userguide/change-log.html (проверено 2026-12-01; tier 3: official site)
3. Document history for the AWS Transform User Guide. AWS Documentation. опубликовано 2026-11-29. https://docs.aws.amazon.com/transform/latest/userguide/doc-history.html (проверено 2026-12-01; tier 3: official site)
4. AWS Transform extends application-centric migration across the lifecycle. Amazon Web Services. опубликовано 2026-11-19. https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-application-centric-migration/ (проверено 2026-12-01; tier 3: official site)
5. AWS Transform continuous modernization is now generally available. Amazon Web Services. опубликовано 2026-08-03. https://aws.amazon.com/about-aws/whats-new/2026/7/aws-transform-continuous-general-available/ (проверено 2026-12-01; tier 3: official site)
6. AWS launches a new continuous modernization capability in AWS Transform. Amazon Web Services. опубликовано 2026-06-15. https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-continuous-modernization/ (проверено 2026-12-01; tier 3: official site)
7. AWS has a chance to showcase its maturity at re:Invent 2026. IT Pro. опубликовано 2026-11-30. https://www.itpro.com/it-infrastructure/cloud-platforms/aws-has-a-chance-to-showcase-its-maturity-at-re-invent-2026 (проверено 2026-12-01; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "AWS Transform." Версия a8b7e271, 2026-12-01. https://mimirwiki.com/ru/wiki/aws-transform
