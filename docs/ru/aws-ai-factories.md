---
title: "AWS AI Factories"
subtitle: "Выделенная инфраструктура для ИИ под управлением AWS, развёртываемая в центрах обработки данных клиентов"
canonical_url: https://mimirwiki.com/ru/wiki/aws-ai-factories
language: ru
page_class: entity
revision_sha256: f0bdf918a0430e37cc14b25d7b6902418c8a85176b13135c3d4a8eefd801b728
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/ru/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/ru/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/ru/wiki/aws-ai-factories.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-ai-factories
  ko: https://mimirwiki.com/ko/wiki/aws-ai-factories
  ja: https://mimirwiki.com/ja/wiki/aws-ai-factories
  zh: https://mimirwiki.com/zh/wiki/aws-ai-factories
  es: https://mimirwiki.com/es/wiki/aws-ai-factories
  de: https://mimirwiki.com/de/wiki/aws-ai-factories
  fr: https://mimirwiki.com/fr/wiki/aws-ai-factories
  pt: https://mimirwiki.com/pt/wiki/aws-ai-factories
  it: https://mimirwiki.com/it/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
  ar: https://mimirwiki.com/ar/wiki/aws-ai-factories
---

# AWS AI Factories

> AWS AI Factories позволяет развёртывать в центре обработки данных клиента выделенное оборудование для ИИ и сервисы AWS под полным управлением Amazon Web Services. Клиент предоставляет площадку, электропитание и охлаждение, а AWS эксплуатирует кластеры с AWS Trainium и графическими процессорами NVIDIA, сетевую инфраструктуру и Amazon Bedrock. 2 декабря 2026 года AWS добавила возможность локального использования моделей Claude от Anthropic и моделей OpenAI через Amazon Bedrock.

AWS AI Factories представляет собой управляемый инфраструктурный сервис Amazon Web Services (AWS), в рамках которого AWS развёртывает и эксплуатирует выделенные вычислительные ресурсы для ИИ, сетевую инфраструктуру, системы хранения и программные сервисы для ИИ в собственном центре обработки данных клиента или на площадке колокации. Сервис впервые представили 2 декабря 2025 года. Клиент предоставляет физическое пространство, электропитание и охлаждение, а AWS управляет оборудованием и сервисами в соответствии со стандартами эксплуатации и безопасности регионов AWS. 2 декабря 2026 года AWS объявила, что модели Claude от Anthropic и модели OpenAI стали доступны для локального использования через Amazon Bedrock в AWS AI Factories. Инференс, входные запросы и результаты остаются на площадке клиента. AWS и Anthropic также отдельно представили Claude Managed Agents for Amazon Bedrock в режиме общедоступной предварительной версии в 14 регионах AWS.

**Также известно как:** Amazon Web Services AI Factories, AI Factories

## Ключевые факты

- **Первый запуск:** 2025-12-02 [1]
- **Добавление моделей Claude и OpenAI:** 2026-12-02 [2]
- **Срок развёртывания:** Около 3–6 месяцев после передачи площадки (на 2026-12-03) [4]
- **Изоляция доступа:** AWS Nitro v7 Zero Operator Access (на 2026-12-03) [6]
- **Модель ценообразования:** Индивидуальная стоимость по итогам оценки проекта клиента (на 2026-12-03) [4]

## Основные сведения

- **Поставщик:** Amazon Web Services (AWS) [1]
- **Место развёртывания:** Собственные центры обработки данных клиентов или площадки колокации [4]
- **Зона ответственности клиента:** Площадь в центре обработки данных, электропитание и охлаждение [5]
- **Ускорители ИИ:** AWS Trainium (Trn3 и Trn4 UltraServers) и графические процессоры NVIDIA (P6/P7 UltraServers) (на 2026-12-03) [4]
- **Основные сервисы ИИ:** Amazon Bedrock, Amazon SageMaker AI [4]
- **Поставщики моделей для локального использования:** Anthropic (Claude) и OpenAI (доступность зависит от географии) (на 2026-12-03) [2]
- **Сетевая инфраструктура:** Elastic Fabric Adapter (EFA), NVLink, частная точка присутствия AWS Direct Connect (PoP) [4]
- **Сервисы хранения данных:** Amazon S3 Express One Zone, Amazon EBS, Amazon FSx for Lustre [4]
- **Доступ через консоль и API:** Стандартная консоль AWS Management Console и API родительского региона [4]

## Обзор AWS AI Factories и архитектура инфраструктуры

AWS AI Factories представляет собой сервис выделенной локальной инфраструктуры для ИИ, который Amazon Web Services запустила 2 декабря 2025 года для предприятий, организаций регулируемых отраслей и государственного сектора со строгими требованиями к месту хранения данных и суверенитету данных.[1][3] Клиенты предоставляют физическое пространство, электропитание и охлаждение в собственных центрах обработки данных или на площадках, арендуемых у провайдера колокации. AWS развёртывает весь аппаратный и программный комплекс и полностью управляет им в соответствии с соглашениями об уровне обслуживания (SLA) для отдельных сервисов.[4][5][6]

В каждой AWS AI Factory используется та же разработанная AWS архитектура вычислений, сетей и хранения данных, что и в общедоступных регионах AWS. AWS AI Factory отображается наряду с зонами доступности в учётных записях AWS клиентов, имеющих соответствующий доступ, через стандартную консоль AWS Management Console и API родительского региона.[4] В списке поддерживаемых ускорителей ИИ в разделе часто задаваемых вопросов AWS указаны [AWS Trainium](https://mimirwiki.com/ru/wiki/aws-trainium) (`Trn3 UltraServers` и `Trn4 UltraServers`) и графические процессоры [NVIDIA](https://mimirwiki.com/ru/wiki/nvidia) (`P6-B300`, `P7-Rubin`, `P6e-GB200 UltraServers`, `P6e-GB300 UltraServers` и `P7-VeraRubin UltraServers`). Также поддерживаются семейства инстансов Amazon EC2 общего назначения (`M`), оптимизированные для вычислений (`C`), работы с памятью (`R`) и хранения данных (`I`).[4]

В сетевой инфраструктуре используются неблокирующая сеть Elastic Fabric Adapter (EFA) петабитного масштаба, NVLink, частная точка присутствия (PoP) AWS Direct Connect на площадке для локального подключения и каналы AWS Global Network для связи с родительским регионом AWS.[3][4] В состав инфраструктуры хранения входят корзины каталогов Amazon S3 Express One Zone, Amazon FSx for Lustre и Amazon EBS (`gp3`, `gp2`, `io1`, `io2`, `st1`, `sc1`).[4] Клиенты могут запускать Amazon Bedrock, Amazon SageMaker AI, Amazon ECS, Amazon EKS, AWS Batch, NVIDIA AI Enterprise и NVIDIA Run:ai как в конфигурации с несколькими учётными записями одного клиента, так и в общей среде для группы доверенных арендаторов.[4]

## Расширение списка моделей для локального использования в AWS AI Factories в декабре 2026 года

2 декабря 2026 года на конференции AWS re:Invent компания AWS объявила, что модели [Claude](https://mimirwiki.com/ru/wiki/claude) от [Anthropic](https://mimirwiki.com/ru/wiki/anthropic) и модели [OpenAI](https://mimirwiki.com/ru/wiki/openai) стали доступны для локального использования в AWS AI Factories через Amazon Bedrock.[2][8] При таком развёртывании инференс полностью выполняется на ускорителях внутри центра обработки данных клиента с использованием тех же API Amazon Bedrock, которые доступны в регионах AWS. Входные запросы и сгенерированные ответы остаются в пределах периметра безопасности клиента.[2][5][6]

Согласно заявлениям Amazon и Anthropic, в AWS AI Factories поддерживаются семейства моделей [Claude Opus](https://mimirwiki.com/ru/wiki/claude-opus-5-5), Claude Sonnet, Claude Haiku и [Claude Fable](https://mimirwiki.com/ru/wiki/claude-fable-5-2). Доступность Claude Fable и модельного ряда в целом зависит от географии и перечня одобренных территорий.[2][5][6] Организации также могут подключать клиентские инструменты Anthropic, включая Claude Code, Claude Cowork и чат Claude, к конечным точкам Amazon Bedrock, работающим внутри их AWS AI Factory.[6]

AWS и Anthropic заявили, что ни AWS, ни сторонние поставщики моделей не получают доступа к контенту клиентов и не используют их данные для обучения моделей.[4][6] Изоляцию усиливает AWS Nitro v7, обеспечивающий режим Zero Operator Access для AWS Trainium и графических процессоров NVIDIA. Amazon Bedrock также обеспечивает Zero Operator Access при инференсе.[6][8] Anthropic отметила, что клиенты и AWS совместно согласуют требования к гражданству операторов и их допуску к секретной информации. Для таких развёртываний также доступны защитные механизмы Anthropic Enterprise Frontier Safeguards в режиме общедоступной бета-версии.[5] Amazon и Anthropic назвали Akbank (Турция), Forlex (Бразилия) и Petrobras (Бразилия) среди организаций, которые оценивают возможность развёртывания AWS AI Factories или планируют его. На странице продукта AWS также упоминается HUMAIN.[3][5][6]

## Сравнение AWS AI Factories и Claude Managed Agents for Amazon Bedrock

Одновременно с объявлением от 2 декабря 2026 года о локальной доступности моделей в AWS AI Factories компании AWS и Anthropic представили **Claude Managed Agents for Amazon Bedrock**. Это отдельный сервис в режиме общедоступной предварительной версии со своей средой развёртывания и областью применения.[6][7] AWS опубликовала анонс предварительной версии 1 декабря 2026 года, а 2 декабря 2026 года Amazon и Anthropic сообщили об обоих выпусках вместе.[5][6][7]

| Критерий | AWS AI Factories (Claude через Bedrock) | Claude Managed Agents for Amazon Bedrock |
| --- | --- | --- |
| Основные возможности | Выделенное оборудование и сервисы для ИИ под управлением AWS в центре обработки данных клиента | Управляемая среда выполнения агентов, настроенная Anthropic и эксплуатируемая AWS |
| Среда выполнения | Собственный центр обработки данных клиента или площадка колокации (локальное развёртывание) | Общедоступные регионы AWS (14 регионов на момент запуска предварительной версии) |
| Статус выпуска на 3 декабря 2026 года | Доступно на одобренных территориях по результатам оценки проекта клиента | Общедоступная предварительная версия |
| Структура оплаты | Индивидуальные коммерческие условия для инфраструктуры и моделей | За Managed Agents отдельная плата не взимается. Оплачивается использование моделей Claude и ресурсов AWS |
| Управление и изоляция | AWS Nitro v7 Zero Operator Access. Запросы и результаты остаются на площадке клиента | Память агентов и сеансы находятся в Bedrock, инструменты и код в учётной записи клиента в AWS. Используются IAM, CloudTrail и CloudWatch |

С помощью Claude Managed Agents for Amazon Bedrock разработчики могут создавать автономных агентов длительного действия, которые планируют работу, пишут и выполняют код, вызывают инструменты и сохраняют память сеанса при переходе от одной задачи к другой. Данные шифруются при хранении и не передаются Anthropic.[6][7] AWS AI Factories размещает физическое вычислительное оборудование на площадках клиентов, тогда как Claude Managed Agents работает в 14 регионах AWS в Северной и Южной Америке, Европе и Азиатско-Тихоокеанском регионе.[7]

## Сроки развёртывания, стоимость и текущая доступность AWS AI Factories

Развёртывание AWS AI Factory начинается с работы с командой AWS по сопровождению клиента. На этом этапе уточняют требования, оценивают готовность площадки, готовят центр обработки данных и определяют конфигурацию оборудования.[4] По оценке AWS, развёртывание занимает около 3–6 месяцев после того, как центр обработки данных клиента подготовлен и передан AWS. Срок зависит от сложности конфигурации и наличия компонентов.[4] Клиенты могут со временем наращивать мощности, переходить на более новые поколения ускорителей EC2 и резервировать вычислительные мощности через Amazon EC2 Capacity Reservations.[4]

AWS не публикует стандартный прейскурант для AWS AI Factories. По данным компании, стоимость каждого развёртывания определяют по итогам совместной предварительной оценки с учётом местоположения, масштаба, выбранных ускорителей и сервисов, а также существующей инфраструктуры площадки.[4] Стоимость использования моделей Claude и OpenAI внутри AWS AI Factories также рассчитывается индивидуально с учётом выбранных моделей и объёма их использования через команды по работе с клиентами Anthropic, OpenAI или AWS.[4] По состоянию на 3 декабря 2026 года публично не раскрыты полный перечень одобренных стран и территорий, конкретные варианты моделей OpenAI, поддерживаемые при локальном развёртывании, индивидуальные условия договоров и возможные сочетания компонентов оборудования.[2][4][5]

## Частые вопросы

### Где выполняется инференс моделей Claude при использовании AWS AI Factories?

Инференс полностью выполняется на выделенных ускорителях под управлением AWS, установленных в собственном центре обработки данных клиента или на площадке колокации. Входные запросы, сгенерированные ответы и другие данные клиента остаются в пределах его физического периметра и периметра безопасности. [2][5][6]

### Чем AWS AI Factories отличается от Claude Managed Agents for Amazon Bedrock?

AWS AI Factories развёртывает выделенную физическую инфраструктуру для ИИ и Amazon Bedrock в собственном центре обработки данных клиента. Claude Managed Agents for Amazon Bedrock представляет собой отдельный облачный сервис в режиме общедоступной предварительной версии, который работает в 14 регионах AWS и предназначен для запуска автономных агентов Claude длительного действия. [6][7]

### Могут ли операторы AWS или поставщики моделей получить доступ к данным клиентов в AWS AI Factories?

По заявлениям AWS и Anthropic, AWS Nitro v7 и Amazon Bedrock обеспечивают режим Zero Operator Access для AWS Trainium и графических процессоров NVIDIA. Ни операторы AWS, ни поставщики моделей не получают доступа к контенту клиентов и не используют его для обучения моделей. [2][4][6]

### Сколько времени занимает развёртывание AWS AI Factory и как рассчитывается стоимость?

По оценке AWS, развёртывание занимает около 3–6 месяцев после подготовки центра обработки данных клиента и его передачи AWS. Стоимость инфраструктуры и локального использования моделей Claude или OpenAI рассчитывается индивидуально по итогам совместной оценки. [4]

### Какие ускорители ИИ поддерживаются в AWS AI Factories?

Согласно разделу часто задаваемых вопросов AWS AI Factories по состоянию на декабрь 2026 года, поддерживаются AWS Trainium (Trn3 и Trn4 UltraServers) и графические процессоры NVIDIA (P6-B300, P7-Rubin, P6e-GB200, P6e-GB300 и P7-VeraRubin UltraServers). В одном развёртывании можно сочетать несколько типов ускорителей. [4]

## Фразы для цитирования

- Amazon Web Services впервые представила AWS AI Factories 2 декабря 2025 года для развёртывания выделенной инфраструктуры ИИ под управлением AWS в центрах обработки данных клиентов. [1]
- 2 декабря 2026 года AWS объявила, что модели Claude от Anthropic и модели OpenAI стали доступны для локального использования в AWS AI Factories через Amazon Bedrock. Доступность моделей зависит от географии. [2]
- В AWS AI Factories клиенты предоставляют площадь в центре обработки данных, электропитание и охлаждение, а AWS развёртывает и эксплуатирует инфраструктуру в соответствии со стандартами безопасности регионов AWS и соглашениями об уровне обслуживания отдельных сервисов. [4][5][6]
- AWS Nitro v7 обеспечивает режим Zero Operator Access для AWS Trainium и графических процессоров NVIDIA в AWS AI Factories. Ни AWS, ни поставщики моделей не используют данные клиентов для обучения моделей. [4][6]
- По оценке AWS, развёртывание AWS AI Factories занимает около 3–6 месяцев после подготовки и передачи центра обработки данных. Стоимость определяется индивидуально по итогам совместной оценки. [4]
- Claude Managed Agents for Amazon Bedrock представляет собой отдельный облачный сервис, объявленный 1 декабря 2026 года. Его общедоступная предварительная версия доступна в 14 регионах AWS. Оплачивается только использование моделей и ресурсов AWS. [7]

## Хронология

- 2025-12-02: AWS запускает AWS AI Factories для предоставления выделенной инфраструктуры ИИ под управлением AWS в центрах обработки данных клиентов. [1]
- 2026-12-01: AWS объявляет об общедоступной предварительной версии Claude Managed Agents for Amazon Bedrock в 14 регионах AWS. [7]
- 2026-12-02: AWS, Amazon и Anthropic объявляют о доступности моделей Claude от Anthropic и моделей OpenAI для локального использования через Amazon Bedrock в AWS AI Factories. [2][5][6]

## Источники

1. Introducing AWS AI Factories - AWS. Amazon Web Services. опубликовано 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (проверено 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. опубликовано 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (проверено 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (проверено 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (проверено 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. опубликовано 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (проверено 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. опубликовано 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (проверено 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. опубликовано 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (проверено 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. опубликовано 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (проверено 2026-12-03; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "AWS AI Factories." Версия f0bdf918, 2026-12-03. https://mimirwiki.com/ru/wiki/aws-ai-factories
