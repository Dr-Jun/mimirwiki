---
title: "Microsoft Copilot"
subtitle: "Корпоративный и потребительский ассистент генеративного ИИ от Microsoft, интегрированный в Windows, Microsoft 365 и Azure"
canonical_url: https://mimirwiki.com/ru/wiki/microsoft-copilot
language: ru
page_class: entity
revision_sha256: bf06a648ab1a18a521d1151d211e35149c099876a62e847ed7e5d9001bf80169
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/microsoft-copilot.md
  txt: https://mimirwiki.com/ru/wiki/microsoft-copilot.txt
  json: https://mimirwiki.com/ru/wiki/microsoft-copilot.json
  jsonld: https://mimirwiki.com/ru/wiki/microsoft-copilot.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-copilot
  ko: https://mimirwiki.com/ko/wiki/microsoft-copilot
  ja: https://mimirwiki.com/ja/wiki/microsoft-copilot
  zh: https://mimirwiki.com/zh/wiki/microsoft-copilot
  es: https://mimirwiki.com/es/wiki/microsoft-copilot
  de: https://mimirwiki.com/de/wiki/microsoft-copilot
  fr: https://mimirwiki.com/fr/wiki/microsoft-copilot
  pt: https://mimirwiki.com/pt/wiki/microsoft-copilot
  it: https://mimirwiki.com/it/wiki/microsoft-copilot
  hi: https://mimirwiki.com/hi/wiki/microsoft-copilot
  ar: https://mimirwiki.com/ar/wiki/microsoft-copilot
---

# Microsoft Copilot

> По состоянию на ноябрь 2026 года Microsoft Copilot включает бесплатный Copilot Chat с веб-поиском по адресу copilot.cloud.microsoft, платные лицензии на места Microsoft 365 Copilot (корпоративная надстройка за 30 долларов в месяц на пользователя; 18-32 доллара в месяц на пользователя для пакетов Microsoft Copilot Business для малого и среднего бизнеса), корпоративный план Microsoft 365 E7, а также агентов Copilot Studio и Cowork, оплачиваемых по факту использования. В конце 2026 года Microsoft расширила каталог моделей за пределы OpenAI, интегрировав модели Claude от Anthropic в качестве одобренного субподрядчика по обработке данных.

Microsoft Copilot: флагманское семейство ассистентов генеративного искусственного интеллекта и платформ агентов корпорации Microsoft Corporation. Оно охватывает потребительские веб- и мобильные интерфейсы, Windows 11, пакеты продуктивности Microsoft 365 и Copilot Studio. Опираясь на передовые базовые модели OpenAI и Anthropic, а также на организационные данные Microsoft Graph (Work IQ), платформа обеспечивает диалоговый поиск, синтез документов и кода, а также многошаговые автономные корпоративные процессы.

**Также известно как:** Microsoft 365 Copilot, Copilot Chat, Copilot Studio, Bing Chat

## Ключевые факты

- **Разработчик:** Microsoft Corporation (SEC CIK 0000789019) [1]
- **Стоимость корпоративной надстройки:** 30 долларов на пользователя в месяц (при годовом обязательстве) (на 2026-11-23) [2]
- **Цены для малого и среднего бизнеса:** Надстройка 18 долларов на пользователя в месяц; 23,50-32 доллара на пользователя в месяц в составе Microsoft 365 Business (на 2026-11-23) [2]
- **Лимит хода агента:** Максимум 90 минут на ход; 200 вызовов инструментов за ход в Copilot Studio (на 2026-11-23) [7]

## Основные сведения

- **Разработчик:** Microsoft Corporation [1]
- **Основной веб-адрес:** copilot.microsoft.com (потребительский) / copilot.cloud.microsoft (работа и учеба) [4]
- **Архитектура привязки к данным:** Microsoft Graph / Work IQ и индекс веб-поиска Bing [4]
- **Поставщики базовых моделей:** OpenAI (Azure OpenAI Service) и Anthropic (субподрядчик Claude) [5]
- **Корпоративное лицензирование:** Надстройка Microsoft 365 Copilot, Microsoft 365 E7, Microsoft Copilot Business [3]
- **Платформа агентов:** Microsoft Copilot Studio (оплата по мере использования или пакетами сообщений) [7]
- **Защита корпоративных данных:** Коммерческие запросы и ответы исключаются из обучения базовых моделей [6]
- **Выручка материнской компании за FY2026:** Общая выручка Microsoft за FY2026 по форме 10-K: 331 839 млн долларов (331,84 млрд долларов) за год, закончившийся 30 июня 2026 года [1]

## Обзор и архитектура продукта

Microsoft Copilot это единый бренд и техническая оркестрационная платформа генеративных ИИ-ассистентов корпорации Microsoft Corporation для потребительских, коммерческих и разработческих сценариев [1][4]. Впервые представленная в 2023 году как Bing Chat и Microsoft 365 Copilot, а затем объединенная под брендом Microsoft Copilot, платформа сочетает большие языковые модели (LLM) с индексами веб-поиска, телеметрией операционной системы и организационными графами предприятий [1][4].

Архитектурной основой коммерческого предложения является **Work IQ** (ранее называвшийся привязкой к Microsoft Graph), который связывает базовые модели с электронной почтой, чатами Microsoft Teams, сайтами SharePoint, документами OneDrive и метаданными календаря арендатора, при этом соблюдает существующее управление доступом на основе ролей (RBAC) и метки конфиденциальности Microsoft Purview [4][6]. Когда аутентифицированный корпоративный пользователь отправляет запрос по адресу `copilot.cloud.microsoft` или внутри приложения Office, оркестратор Copilot выполняет предобработку и семантический поиск в пределах области Microsoft Graph, доступной пользователю, дополняет запрос найденными ссылками, направляет данные выбранной LLM и выполняет постобработку проверок соответствия, привязки к данным и принципов ответственного ИИ, прежде чем передать ответ потоком [4][6].

## Уровни продукта, Microsoft 365 E7 и цены

Microsoft строит Copilot на основе бесплатного потребительского доступа, базового коммерческого чата, полноценных надстроек продуктивности с оплатой за место и потребления агентов с оплатой по использованию [2][3][4]:

| Уровень / План | Целевая аудитория | Ключевые возможности | Цены (на ноябрь 2026) |
| --- | --- | --- | --- |
| **Microsoft Copilot (потребительский)** | Частные пользователи | Чат с веб-поиском, генерация изображений, голос, приложения для Windows и мобильных устройств | Бесплатно (с платным уровнем Copilot Pro) [4] |
| **Microsoft Copilot Chat** | Коммерческие и образовательные пользователи Entra ID | Чат с веб-поиском и защитой корпоративных данных (EDP), Copilot Pages, агенты с оплатой по использованию | Включен в подходящие лицензии M365; агенты оплачиваются по использованию [4] |
| **Microsoft Copilot Business** | Малый и средний бизнес (до 300 пользователей) | Copilot с доступом к рабочим данным в Word, Excel, PowerPoint, Outlook, Teams | 18 долларов/пользователь/мес. надстройка; 23,50-32 доллара/пользователь/мес. в составе M365 Business [2] |
| **Microsoft 365 Copilot (корпоративный)** | Корпоративные тенанты (требуются E3/E5) | Полная привязка через Work IQ, встроенные навыки приложений, включенное потребление агентов Copilot Studio | 30 долларов/пользователь/мес. (при годовом обязательстве) [2][3] |
| **Microsoft 365 E7** | Крупные корпоративные развертывания | Комплексный корпоративный пакет, объединяющий M365 E5, Microsoft 365 Copilot и расширенные возможности агентов | Цены по корпоративному соглашению [3] |

Помимо лицензирования по местам, Microsoft ввела модели оплаты по потреблению для специализированных автономных процессов, включая **Copilot Cowork**, **Copilot Code** и **Copilot Autopilot**, которые могут оплачиваться по мере использования через привязанную подписку Azure или через предоплаченные пакеты Copilot Credit [3][5].

## Оркестрация нескольких моделей и интеграция Anthropic

Ранние версии Microsoft Copilot опирались исключительно на модели OpenAI, размещенные в Azure OpenAI Service, однако в 2025-2026 годах Microsoft расширила Copilot до платформы оркестрации нескольких моделей [4][5]. Как указано в документации Microsoft по коммерческим службам и Microsoft Learn, Microsoft использует собственные внутренние модели наряду с передовыми моделями как OpenAI, так и Anthropic [4][5].

В частности, Microsoft подключила **Anthropic** в качестве официального субподрядчика по обработке данных Microsoft Online Services, что позволяет администраторам предприятий и разработчикам Copilot Studio включать модели Claude от Anthropic для глубоких рассуждений, написания кода и многошаговых исследовательских процессов в Microsoft 365 Copilot, Copilot Cowork и Copilot Studio [5]. При вызове моделей Anthropic данные клиента по-прежнему регулируются коммерческими условиями Microsoft и обязательствами по защите корпоративных данных (EDP), хотя запросы могут обрабатываться на управляемой инфраструктуре Anthropic в соответствии с соглашениями о защите данных субподрядчиков, в зависимости от региональной доступности [5][6].

## Copilot Studio и квоты времени выполнения агентов

Microsoft Copilot Studio служит средой разработки агентов с низким и высоким порогом входа для создания пользовательских декларативных агентов, автономных процессов и агентов, работающих с компьютером, которые публикуются напрямую в Microsoft Copilot Chat и Microsoft Teams [4][7]. Чтобы предотвратить неконтролируемое выполнение и управлять оркестрацией нескольких агентов, Microsoft устанавливает строгие квоты времени выполнения и эксплуатационные ограничения для агентов Copilot Studio [7]:

- **Максимальная продолжительность хода**: один ход оркестрации агента может выполняться до **90 минут** (5 400 секунд), после чего происходит тайм-аут [7].
- **Вызовы инструментов за ход**: один ход поддерживает до **200 вызовов инструментов** через коннекторы, действия и плагины [7].
- **Тайм-аут отдельного инструмента и коннектора**: стандартные синхронные выполнения инструментов или коннекторов завершаются по тайм-ауту через **120 секунд** [7].
- **Тайм-аут потока агента и рабочего процесса**: встроенные выполнения Power Automate и рабочих процессов агентов имеют лимит синхронного выполнения **660 секунд** (11 минут) [7].
- **Подключенные и внешние агенты**: вызовы, делегированные внутренним подключенным агентам Copilot Studio, могут выполняться до **5 400 секунд** (90 минут), тогда как обращения к внешним агентам A2A/MCP истекают по тайм-ауту через **300 секунд** (5 минут) [7].
- **Контекст диалога и потоковая передача**: оркестрация поддерживает скользящее окно контекста из **100 сообщений** на диалог, а потоковые ответы в Microsoft Teams ограничены **2 минутами** на сегмент потока [7].

## Защита корпоративных данных и управление

Для коммерческих, государственных и образовательных организаций, выполняющих вход с учетной записью Microsoft Entra ID, Microsoft применяет **защиту корпоративных данных (Enterprise Data Protection, EDP)** в соответствии с Условиями продуктов Microsoft и Дополнением об обработке данных (DPA) [6]. В рамках EDP запросы пользователей, загруженные файлы, данные привязки Microsoft Graph и сгенерированные ответы логически изолированы для каждого тенанта, зашифрованы при передаче и хранении и **никогда не используются для обучения публичных или базовых больших языковых моделей** [6].

Copilot строго наследует существующие политики управления Microsoft Purview: если документ зашифрован с помощью Rights Management Services (RMS) или имеет метку конфиденциальности, ограничивающую извлечение, Copilot либо блокирует суммаризацию, либо переносит ограничительную метку и водяной знак непосредственно на сгенерированный результат [6]. Администраторы могут проверять все запросы, вызовы инструментов агентов и ссылки через Microsoft Purview Audit, Communication Compliance и eDiscovery [6].

## Частые вопросы

### В чем разница между Microsoft Copilot Chat и Microsoft 365 Copilot?

Microsoft Copilot Chat это базовый ассистент с веб-поиском, который включен без дополнительной оплаты за место для подходящих рабочих и учебных учетных записей Microsoft Entra ID по адресу copilot.cloud.microsoft. Он предлагает защиту корпоративных данных (EDP) и доступ к агентам с оплатой по использованию. Microsoft 365 Copilot (30 долларов в месяц на пользователя для предприятий) добавляет привязку Work IQ (Microsoft Graph) к электронной почте, чатам и файлам пользователя, а также прямую интеграцию в Word, Excel, PowerPoint, Outlook и Teams. [2][4]

### Сколько стоит Microsoft Copilot Business для малого и среднего бизнеса?

Для малого и среднего бизнеса (до 300 мест) Microsoft Copilot Business доступен как отдельная надстройка за 18 долларов на пользователя в месяц или в составе планов Microsoft 365 Business Basic, Standard или Premium по льготным ставкам от 23,50 до 32 долларов на пользователя в месяц при годовом обязательстве. [2]

### Использует ли Microsoft Copilot модели Claude от Anthropic наряду с моделями OpenAI?

Да. Microsoft строит Copilot на многомодельной архитектуре и назначила Anthropic официальным субподрядчиком Online Services. Это позволяет корпоративным тенантам использовать модели Claude от Anthropic в Microsoft 365 Copilot, Copilot Studio и Copilot Cowork наряду с моделями OpenAI и Microsoft. [4][5]

### Каковы лимиты выполнения и вызовов инструментов для агентов в Microsoft Copilot Studio?

По состоянию на конец 2026 года ход агента Copilot Studio может выполняться до 90 минут (5 400 секунд) и выполнять до 200 вызовов инструментов за ход. Отдельные синхронные вызовы инструментов истекают по тайм-ауту через 120 секунд, потоки агентов через 660 секунд, а вызовы внешних агентов через 300 секунд. [7]

### Использует ли Microsoft корпоративные запросы Copilot для обучения своих базовых ИИ-моделей?

Нет. В соответствии с обязательствами Microsoft по защите корпоративных данных (EDP) для коммерческих пользователей Entra ID запросы, контекст, полученный из Microsoft Graph, и сгенерированные ответы остаются изолированными внутри границ клиента и не используются для обучения базовых моделей. [6]

## Фразы для цитирования

- Microsoft 365 Copilot стоит 30 долларов в месяц на пользователя для корпоративных планов, тогда как Microsoft Copilot Business предлагает надстройку за 18 долларов в месяц на пользователя и пакеты для малого и среднего бизнеса за 23,50-32 доллара в месяц на пользователя. [2][3]
- Microsoft подключила Anthropic в качестве субподрядчика Online Services для предоставления моделей Claude в Microsoft 365 Copilot, Copilot Studio и Copilot Cowork. [5]
- Microsoft Copilot Studio устанавливает максимальную продолжительность хода 90 минут (5 400 секунд) и до 200 вызовов инструментов за ход. [7]
- Отдельные вызовы инструментов в Copilot Studio истекают по тайм-ауту через 120 секунд, рабочие процессы агентов через 660 секунд, а вызовы внешних агентов через 300 секунд. [7]
- В рамках защиты корпоративных данных (EDP) запросы и ответы коммерческих пользователей Entra ID не используются для обучения базовых моделей. [6]

## Хронология

- 2023-02: Microsoft запускает первоначального ИИ-ассистента для поиска под названием Bing Chat. [1]
- 2023-11: Microsoft 365 Copilot становится общедоступным для корпоративных клиентов, а Bing Chat переименовывается в Microsoft Copilot. [1]
- 2026-06-30: Microsoft завершает FY2026 с годовой выручкой 331,84 млрд долларов и в форме 10-K сообщает о расширении Copilot на Microsoft 365, Windows, GitHub и инфраструктуру Azure AI. [1]
- 2026-11: Microsoft раскрывает подробности о Microsoft 365 E7, ценах Microsoft Copilot Business для малого и среднего бизнеса (18-32 доллара в месяц на пользователя), интеграции субподрядчика Anthropic Claude и расширенных лимитах времени выполнения Copilot Studio: 90 минут и 200 вызовов инструментов. [2][3][5][7]

## Источники

1. Microsoft Corporation Form 10-K for the Fiscal Year Ended June 30, 2026. U.S. Securities and Exchange Commission (SEC). опубликовано 2026-07-29. https://www.sec.gov/Archives/edgar/data/789019/000119312526323660/msft-20260630.htm (проверено 2026-11-23; tier 1: government or public registry)
2. Microsoft Copilot Plans and Pricing - AI for Business | Microsoft 365. Microsoft Corporation. https://www.microsoft.com/en-us/copilot/pricing/business (проверено 2026-11-23; tier 3: official site)
3. License Options for Microsoft Copilot | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options (проверено 2026-11-23; tier 3: official site)
4. What is Microsoft Copilot? | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/copilot-overview (проверено 2026-11-23; tier 3: official site)
5. Claude models from Anthropic in Microsoft Online Services | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor (проверено 2026-11-23; tier 3: official site)
6. Enterprise data protection in Microsoft Copilot and Microsoft Copilot Chat | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/enterprise-data-protection (проверено 2026-11-23; tier 3: official site)
7. Agent runtime limits - Microsoft Copilot Studio | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/runtime-limits (проверено 2026-11-23; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Microsoft Copilot." Версия bf06a648, 2026-11-23. https://mimirwiki.com/ru/wiki/microsoft-copilot
