---
title: "GPT-6 Cyber"
subtitle: "Специализированная модель ИИ OpenAI для кибербезопасности уровня Daybreak Red, предназначенная для авторизованного поиска уязвимостей"
canonical_url: https://mimirwiki.com/ru/wiki/gpt-6-cyber
language: ru
page_class: entity
revision_sha256: cc32097ca517de188bca656603004d6513f69ac47a8c6b454aa10f7df00a95f6
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/gpt-6-cyber.md
  txt: https://mimirwiki.com/ru/wiki/gpt-6-cyber.txt
  json: https://mimirwiki.com/ru/wiki/gpt-6-cyber.json
  jsonld: https://mimirwiki.com/ru/wiki/gpt-6-cyber.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-6-cyber
  ko: https://mimirwiki.com/ko/wiki/gpt-6-cyber
  ja: https://mimirwiki.com/ja/wiki/gpt-6-cyber
  zh: https://mimirwiki.com/zh/wiki/gpt-6-cyber
  es: https://mimirwiki.com/es/wiki/gpt-6-cyber
  de: https://mimirwiki.com/de/wiki/gpt-6-cyber
  fr: https://mimirwiki.com/fr/wiki/gpt-6-cyber
  pt: https://mimirwiki.com/pt/wiki/gpt-6-cyber
  it: https://mimirwiki.com/it/wiki/gpt-6-cyber
  hi: https://mimirwiki.com/hi/wiki/gpt-6-cyber
  ar: https://mimirwiki.com/ar/wiki/gpt-6-cyber
---

# GPT-6 Cyber

> Впервые представленная OpenAI 5 ноября 2026 года, модель GPT-6 Cyber является специализированной по безопасности версией GPT-6 Astra и преемницей GPT-5.6 Cyber в программе OpenAI Daybreak Red. 1 декабря 2026 года на конференции AWS re:Invent компании OpenAI и AWS расширили доступность GPT-6 Cyber для соответствующих требованиям и одобренных клиентов в Amazon Bedrock наряду с моделями Daybreak Blue: GPT-6 Sol и GPT-6 Luna. OpenAI также объявила о выделении до 25 миллионов долларов США в виде кредитов AWS, финансируемых OpenAI (по 50 000 долларов на каждого подходящего клиента из сферы критически важных услуг, со сроком действия до 31 марта 2027 года), и о планируемой интеграции с AWS Continuum.

GPT-6 Cyber (представленная на Amazon Bedrock под названием Daybreak Red: GPT-6 Cyber) представляет собой специализированную модель ИИ для кибербезопасности, разработанную OpenAI для авторизованного выявления уязвимостей, проверки эксплойтов и защитного исправления.

**Также известно как:** Daybreak Red: GPT-6 Cyber, OpenAI GPT-6 Cyber

## Ключевые факты

- **Разработчик:** OpenAI [1]
- **Первый запуск:** 5 ноября 2026 года [1]
- **Запуск в Bedrock:** 1 декабря 2026 года (подходящие клиенты) [2]
- **Уровень программы:** Daybreak Red (версия GPT-6 Astra) [6]
- **Контекстное окно:** 1 050 000 токенов (Amazon Bedrock) [6]

## Основные сведения

- **Название модели:** GPT-6 Cyber (Daybreak Red: GPT-6 Cyber) [6]
- **Разработчик:** OpenAI [1]
- **Первое объявление:** 5 ноября 2026 года [1]
- **Запуск в Bedrock:** 1 декабря 2026 года [6]
- **Происхождение:** Версия GPT-6 Astra; преемница GPT-5.6 Cyber [6]
- **Политика доступа:** Ограничено одобренными клиентами (Trusted Access) [6]
- **Контекстное окно:** 1 050 000 токенов [6]
- **Тонкая настройка:** Не поддерживается в Amazon Bedrock [6]
- **Минимальный срок окончания поддержки:** Не ранее 1 декабря 2027 года [6]
- **Кредитная программа:** До $25 млн всего ($50 тыс. на подходящего клиента) [2]

## Обзор GPT-6 Cyber и происхождение модели

GPT-6 Cyber представляет собой специализированную модель ИИ для кибербезопасности, разработанную OpenAI и отнесенную к уровню Red программы безопасности Daybreak от OpenAI. Согласно карточке модели на Amazon Bedrock, Daybreak Red: GPT-6 Cyber является специализированным для кибербезопасности вариантом OpenAI GPT-6 Astra и прямой преемницей GPT-5.6 Cyber.[6]

OpenAI впервые представила GPT-6 Cyber 5 ноября 2026 года, описав ее как модель, обученную находить и проверять эксплуатируемые уязвимости, а также помогать с их устранением при строгом соблюдении границ области тестирования, заданных исследователями. OpenAI и AWS разграничивают Daybreak Red (GPT-6 Cyber) и Daybreak Blue, куда входят GPT-6 Sol и GPT-6 Luna.[1][2][3]

## Заявленные возможности и соблюдение границ GPT-6 Cyber

В своем объявлении от 5 ноября 2026 года OpenAI сообщила, что GPT-6 Cyber набрала 48,5% в тесте ExploitGym, оценивающем способность модели проэксплуатировать указанную уязвимость, по сравнению с 32,1% у GPT-5.6 Cyber (относительное улучшение на 51%). OpenAI также заявила, что внутренние исследователи использовали GPT-6 Cyber для разработки 948 эксплойтов повышения привилегий в Linux и выявления 81 ранее неизвестной критической уязвимости высокой степени серьезности в Firefox.[1]

Чтобы снизить риск непреднамеренного тестирования за пределами разрешенной области, OpenAI целенаправленно обучала GPT-6 Cyber соблюдению границ. В оценке согласованности OpenAI модель избегала эксплуатации сервисов вне заданной области в 99,93% тестов без промпта развертывания и в 100% тестов с промптом развертывания.[1]

## GPT-6 Cyber в Amazon Bedrock и средства управления

1 декабря 2026 года на AWS re:Invent компании OpenAI и AWS объявили, что GPT-6 Cyber (Daybreak Red), а также GPT-6 Sol и GPT-6 Luna (Daybreak Blue) стали доступны в Amazon Bedrock для подходящих и одобренных клиентов в поддерживаемых регионах. В Bedrock модель GPT-6 Cyber поддерживает контекстное окно в 1 050 000 токенов, не поддерживает тонкую настройку и доступна через конечные точки bedrock-runtime и bedrock-mantle.[2][3][6]

Из-за применимости модели в наступательной безопасности доступ в Amazon Bedrock ограничен программами AWS Trusted Access. Клиенты также должны выбрать конфигурацию хранения данных безопасности: подключить Private Safety Processing (публичная предварительная версия), при которой сохраняемый контент помещается в собственный бакет Amazon S3 клиента и шифруется ключом AWS KMS клиента, либо использовать управляемое Amazon хранилище через режим хранения данных aws_review. Amazon Bedrock указывает минимальный срок окончания поддержки не ранее 1 декабря 2027 года с переходным периодом не менее шести месяцев.[6]

## Кредитная программа GPT-6 Cyber, AWS Continuum и планы развития

Одновременно с запуском в Bedrock компания OpenAI объявила о выделении до 25 миллионов долларов США в виде финансируемых OpenAI кредитов AWS для подходящих клиентов AWS из отраслей критически важных услуг, включая здравоохранение и финансовые услуги. Каждая отвечающая требованиям организация может получить до 50 000 долларов на использование подходящих моделей Daybreak в Amazon Bedrock; срок действия кредитов истекает 31 марта 2027 года. Право на участие в кредитной программе оценивается отдельно от одобрения доступа к модели.[2][4][5]

OpenAI и AWS также объявили о планах связать AWS Continuum для уязвимостей кода с Daybreak и Codex, чтобы команды безопасности могли расставлять приоритеты для эксплуатируемых недостатков на основе актуальных сведений о сети и разрешениях AWS, и привели JPMorgan Chase в качестве корпоративного клиента, применяющего модели OpenAI Cyber в Bedrock для red teaming и тестирования на проникновение. Кроме того, OpenAI анонсировала скорый выход GPT-6.2 Cyber в Bedrock, однако точная дата выпуска, фактический объем выплаченных кредитов и измеренные результаты корпоративного внедрения на 2 декабря 2026 года остаются неподтвержденными.[2][4]

## Частые вопросы

### Когда GPT-6 Cyber была впервые выпущена и когда запущена в Amazon Bedrock?

OpenAI впервые представила GPT-6 Cyber 5 ноября 2026 года. Объявление от 1 декабря 2026 года на AWS re:Invent расширило доступность модели на подходящих клиентов Amazon Bedrock. [1][2]

### В чем разница между Daybreak Red и Daybreak Blue в Amazon Bedrock?

В рамках программы OpenAI Daybreak в Amazon Bedrock обозначение Daybreak Red относится к GPT-6 Cyber, тогда как Daybreak Blue охватывает модели GPT-6 Sol и GPT-6 Luna. [2][3]

### Кто может получить доступ к GPT-6 Cyber в Amazon Bedrock?

Доступ ограничен одобренными и подходящими клиентами в рамках программ Trusted Access в поддерживаемых регионах AWS. Пользователи также должны включить либо Private Safety Processing с собственным бакетом S3 и ключом KMS, либо управляемое Amazon хранение данных aws_review. [6]

### Как работает кредитная программа OpenAI Daybreak для AWS?

OpenAI объявила о выделении до 25 миллионов долларов США в виде финансируемых OpenAI кредитов AWS для подходящих клиентов AWS из секторов критически важных услуг, предоставляя до 50 000 долларов на клиента для подходящих моделей Daybreak в Bedrock. Срок действия кредитов истекает 31 марта 2027 года, а право на кредиты не зависит от одобрения доступа к модели. [2][5]

## Фразы для цитирования

- OpenAI представила GPT-6 Cyber 5 ноября 2026 года, сообщив о результате 48,5% в тесте ExploitGym против 32,1% у GPT-5.6 Cyber. [1]
- Документация AWS описывает Daybreak Red: GPT-6 Cyber как специализированный для кибербезопасности вариант GPT-6 Astra и преемницу GPT-5.6 Cyber с контекстным окном 1 050 000 токенов. [6]
- 1 декабря 2026 года OpenAI и AWS открыли доступ к Daybreak Red (GPT-6 Cyber) и Daybreak Blue (GPT-6 Sol и GPT-6 Luna) в Amazon Bedrock для подходящих клиентов. [2][3][4]
- OpenAI объявила о финансировании до 25 миллионов долларов США в виде кредитов AWS (по 50 000 долларов на подходящего клиента из сферы критически важных услуг) со сроком действия до 31 марта 2027 года. [2][4][5]
- Доступ к GPT-6 Cyber в Bedrock требует одобрения Trusted Access и использования Private Safety Processing (S3/KMS клиента) либо управляемого Amazon хранения aws_review. [6]
- OpenAI предварительно анонсировала скорое появление GPT-6.2 Cyber в Amazon Bedrock без объявления конкретной даты выпуска. [2]

## Хронология

- 2026-11-05: OpenAI представляет GPT-6 Cyber, сообщая о росте показателей в ExploitGym по сравнению с GPT-5.6 Cyber и оценках соблюдения границ для авторизованных исследований безопасности. [1]
- 2026-12-01: OpenAI и AWS запускают Daybreak Red: GPT-6 Cyber и модели Daybreak Blue в Amazon Bedrock для подходящих клиентов наряду с кредитами AWS на сумму до 25 млн долларов и планами интеграции AWS Continuum. [2][3][4]
- 2027-03-31: Запланированная дата истечения срока действия финансируемых OpenAI кредитов AWS Daybreak, объявленных на AWS re:Invent 2026. [2]

## Источники

1. GPT-6 Cyber: Advancing the frontier of aligned cybersecurity agents. OpenAI. опубликовано 2026-11-05. https://openai.com/index/introducing-gpt-6-cyber/ (проверено 2026-12-02; tier 3: official site)
2. OpenAI and AWS expand partnership at re:Invent. OpenAI. опубликовано 2026-12-01. https://openai.com/index/openai-aws-reinvent-2026/ (проверено 2026-12-02; tier 3: official site)
3. Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol & GPT-6 Luna from OpenAI are now available on Amazon Bedrock. Amazon Web Services. опубликовано 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/ (проверено 2026-12-02; tier 3: official site)
4. AWS and OpenAI partner to help enterprises secure, build, and scale AI. Amazon (About Amazon). опубликовано 2026-12-01. https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai (проверено 2026-12-02; tier 3: official site)
5. OpenAI and AWS Partner Overview. OpenAI. https://openai.com/business/partners/aws/ (проверено 2026-12-02; tier 3: official site)
6. Daybreak Red: GPT-6 Cyber - Amazon Bedrock User Guide. Amazon Web Services. опубликовано 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-cyber.html (проверено 2026-12-02; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "GPT-6 Cyber." Версия cc32097c, 2026-12-02. https://mimirwiki.com/ru/wiki/gpt-6-cyber
