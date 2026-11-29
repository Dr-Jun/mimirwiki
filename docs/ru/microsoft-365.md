---
title: "Microsoft 365"
subtitle: "Облачный пакет продуктивности Microsoft, объединяющий приложения Office, Exchange Online и Teams"
canonical_url: https://mimirwiki.com/ru/wiki/microsoft-365
language: ru
page_class: entity
revision_sha256: 4f95966c07d90320109310c8bb5c59cffc7c404be8442c9c15ba586d99ec5430
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/microsoft-365.md
  txt: https://mimirwiki.com/ru/wiki/microsoft-365.txt
  json: https://mimirwiki.com/ru/wiki/microsoft-365.json
  jsonld: https://mimirwiki.com/ru/wiki/microsoft-365.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-365
  ko: https://mimirwiki.com/ko/wiki/microsoft-365
  ja: https://mimirwiki.com/ja/wiki/microsoft-365
  zh: https://mimirwiki.com/zh/wiki/microsoft-365
  es: https://mimirwiki.com/es/wiki/microsoft-365
  de: https://mimirwiki.com/de/wiki/microsoft-365
  fr: https://mimirwiki.com/fr/wiki/microsoft-365
  pt: https://mimirwiki.com/pt/wiki/microsoft-365
  it: https://mimirwiki.com/it/wiki/microsoft-365
  hi: https://mimirwiki.com/hi/wiki/microsoft-365
  ar: https://mimirwiki.com/ar/wiki/microsoft-365
---

# Microsoft 365

> Microsoft 365 объединяет приложения Office с облачными сервисами, включая Exchange Online и Teams. Публичная копия постинцидентного отчета Microsoft от 20 ноября 2026 года (Post Incident Report) связывает сбой 12 ноября 2026 года (EX1550543/MO1550821) со скрытым дефектом Windows на шлюзах Exchange Online в сочетании с плановым обслуживанием, перенаправлением трафика Teams и пиковой нагрузкой. Состояние сервиса можно проверить в центре администрирования Microsoft 365, на публичной странице состояния сервисов Microsoft или через @MSFT365status в X.

Microsoft 365 - облачный пакет продуктивности Microsoft для организаций и частных пользователей, который объединяет Office в веб-версии, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive for Business и Microsoft 365 Copilot. 12 ноября 2026 года скрытый дефект Windows на сетевых шлюзах Exchange Online вызвал крупный сбой Microsoft 365, а 24 ноября 2026 года агентство Reuters сообщило, что Microsoft объявила внутренний режим «Code Red» для пересмотра предотвращения инцидентов и восстановления после них.

**Также известно как:** M365, Office 365

## Ключевые факты

- **Разработчик:** Microsoft Corporation [1]
- **Каналы информации о состоянии сервисов:** Центр администрирования Microsoft 365 (admin.microsoft.com), публичная страница состояния сервисов, @MSFT365status в X [2]
- **Идентификаторы сбоя ноября 2026 года:** EX1550543 / MO1550821 (начался 12 ноября 2026 года; активное влияние на клиентов завершилось 13 ноября 2026 года в 16:10) (на 2026-11-25) [4]
- **Сообщаемая внутренняя реакция:** 24 ноября 2026 года Reuters сообщило, что Microsoft объявила «Code Red», ссылаясь на внутренние меморандумы (на 2026-11-25) [5]

## Основные сведения

- **Название продукта:** Microsoft 365 [1]
- **Разработчик:** Microsoft Corporation [1]
- **Основные облачные сервисы:** Exchange Online, Microsoft Teams, Office в веб-версии, SharePoint Online, OneDrive for Business, Copilot [2]
- **Серверная часть обмена сообщениями:** Exchange Online (электронная почта, календарь, контакты, задачи; интегрирован с Microsoft Entra ID) [3]
- **Портал статуса для администраторов:** https://admin.microsoft.com (страница «Состояние сервиса») [2]
- **Постинцидентный отчет за ноябрь 2026 года:** EX1550543 / MO1550821 (от 20 ноября 2026 года) [4]

## Обзор платформы Microsoft 365

Microsoft 365 - облачное решение по подписке, созданное Microsoft для поддержки коммуникации, совместной работы и продуктивности при работе с документами в организациях.[1][2] В число основных сервисов, отслеживаемых в рамках Microsoft 365, входят Office в веб-версии, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive for Business и Microsoft 365 Copilot.[2][4]

Exchange Online служит размещенным сервисом обмена сообщениями Microsoft 365: он обеспечивает доступ к электронной почте, календарю, контактам и задачам на ПК, в веб-браузерах и на мобильных устройствах и интегрируется с Microsoft Entra ID для управления идентификацией и политиками.[3]

## Сбой Exchange Online в Microsoft 365 12 ноября 2026 года

12 ноября 2026 года Microsoft 365 столкнулся с масштабным сбоем в работе сервиса, зафиксированным под идентификаторами инцидентов EX1550543 и MO1550821.[4] Согласно публичной копии постинцидентного отчета Microsoft от 20 ноября 2026 года, скрытый дефект Windows, характерный именно для конфигурации Exchange Online (и отсутствующий в стандартных развертываниях Windows), привел к тому, что сетевые шлюзы Microsoft 365, которые использует Exchange Online, перестали отвечать под нагрузкой.[4]

В отчете указано, что дефект проявился из-за трех одновременных эксплуатационных условий: снижения производственной мощности из-за плановых работ, перенаправления трафика Microsoft Teams на шлюзы Exchange Online и пиковой нагрузки в Северной Америке.[4] Затем автоматическое перераспределение трафика распределило нагрузку на оставшиеся исправные серверы по всему миру, что нарушило доступ к почтовым ящикам Exchange Online и зависящие от него функции Copilot, Teams, SharePoint Online, OneDrive for Business, Defender, Purview, Fabric, Intune, Planner, Power Apps, To Do, Power BI и Universal Print.[4]

Microsoft продлила окно повторной доставки почты Exchange Online до 48 часов, чтобы поставленные в очередь письма не возвращались как недоставленные, подтвердила, что активное влияние на клиентов завершилось 13 ноября 2026 года в 16:10, и опубликовала итоговые обновления для клиентов 14 ноября 2026 года в 04:15.[4] Запланированные меры по устранению, указанные в отчете, рассчитаны на 4-й квартал 2026 календарного года (CY26 Q4) и 1-й квартал 2027 календарного года (CY27 Q1). Они включают изоляцию пулов сетевых шлюзов по типу нагрузки, ограничение аварийного переключения Teams затронутыми регионами и расширение тестирования под пиковой нагрузкой.[4]

## Сообщения СМИ о «Code Red» в Microsoft 365

24 и 25 ноября 2026 года внимание к Microsoft 365 возобновилось после того, как Reuters со ссылкой на внутренние меморандумы сообщило, что Microsoft объявила «Code Red», чтобы пересмотреть способы предотвращения крупных сбоев и реагирования на них.[5][7] Согласно освещению эксклюзивного материала Reuters в The Next Web и 9to5Mac, президент M365 Core Джейсон Хендерсон назвал этот сбой наиболее сильно затронувшим клиентов инцидентом в истории Exchange Online и заявил, что «Code Red» сделал эту работу главным приоритетом команды.[5][6]

В том же материале цитировался меморандум корпоративного вице-президента Аманды Сильвер, в котором описывался «туман войны» (fog of war) при реагировании на инцидент: сотрудники обменялись более чем 11 000 сообщениями в 11 чатах Teams, а диагностические данные хранились в отдельных внутренних системах отслеживания.[5] 9to5Mac также сообщил, что в пиковый момент более 80 процентов серверов-шлюзов не отвечали, а Microsoft стремится устранять будущие инциденты менее чем за час.[6] Microsoft не опубликовала полный текст внутренних меморандумов и общее количество затронутых пользователей.[5]

## Мониторинг состояния сервисов Microsoft 365

Администраторы Microsoft 365 могут проверить, является ли проблема известным сбоем сервиса, на странице «Состояние сервиса» в центре администрирования Microsoft 365 по адресу admin.microsoft.com.[2] В документации Microsoft отмечено, что учетные записи с ролями «Администратор службы поддержки» (Service Support admin) или «Администратор helpdesk» (Helpdesk admin) могут просматривать обновления о состоянии сервисов непосредственно в центре администрирования.[2]

Если пользователи или администраторы не могут войти в центр администрирования Microsoft 365 во время сбоя, Microsoft рекомендует проверить публичную страницу состояния сервисов Microsoft на наличие известных проблем со входом и следить за @MSFT365status в X, где публикуются обновления по отдельным событиям.[2]

## Частые вопросы

### Почему Outlook, Teams и Copilot были затронуты одновременно во время сбоя Microsoft 365 12 ноября 2026 года?

Согласно публичной копии постинцидентного отчета Microsoft от 20 ноября 2026 года (EX1550543/MO1550821), скрытый дефект Windows привел к отказу сетевых шлюзов Exchange Online при одновременном действии плановых работ, перенаправленного трафика Teams и пиковой нагрузки в Северной Америке. Это нарушило работу Exchange Online и зависящих от него функций в Teams, Copilot, SharePoint, OneDrive и других сервисах Microsoft 365. [4]

### Где пользователи и администраторы могут проверить статус сбоев Microsoft 365?

Администраторы могут просмотреть страницу «Состояние сервиса» в центре администрирования Microsoft 365 (admin.microsoft.com). Если вход в центр администрирования недоступен, Microsoft рекомендует проверить публичную страницу состояния сервисов или @MSFT365status в X. [2]

### Что такое «Code Red» Microsoft 365, о котором сообщалось в ноябре 2026 года?

Reuters сообщило 24 ноября 2026 года, ссылаясь на внутренние меморандумы, что Microsoft объявила «Code Red», то есть инженерную работу с наивысшим приоритетом, направленную на улучшение предотвращения сбоев, диагностики и скорости восстановления после сбоя Exchange Online 12-13 ноября 2026 года. Полные внутренние меморандумы не опубликованы. [5][6][7]

### Какие долгосрочные исправления перечислены в постинцидентном отчете Microsoft от 20 ноября 2026 года?

Публичная копия отчета содержит инженерные меры на 4-й квартал 2026 года и 1-й квартал 2027 года (CY26 Q4 и CY27 Q1). В их число входят изоляция пулов мощности сетевых шлюзов по типу нагрузки, ограничение аварийного переключения Teams затронутыми регионами, устранение каскадного распространения трафика между регионами и расширение тестирования под пиковой нагрузкой. [4]

## Фразы для цитирования

- Публичная копия постинцидентного отчета Microsoft от 20 ноября 2026 года (EX1550543/MO1550821) утверждает, что скрытый дефект Windows на шлюзах Exchange Online вызвал сбой 12 ноября 2026 года, затронувший Exchange Online и зависящие от него сервисы Microsoft 365. [4]
- Microsoft подтвердила, что активное влияние на клиентов завершилось 13 ноября 2026 года в 16:10, а итоговые обновления по инциденту были опубликованы 14 ноября 2026 года в 04:15. [4]
- Reuters сообщило 24 ноября 2026 года со ссылкой на внутренние меморандумы, что Microsoft объявила «Code Red» после сбоя; полные внутренние меморандумы и общее количество затронутых пользователей Microsoft не публиковала. [5][6][7]
- Администраторы Microsoft 365 могут отслеживать известные инциденты на странице «Состояние сервиса» в центре администрирования Microsoft 365 (admin.microsoft.com), на публичной странице состояния сервисов или через @MSFT365status в X. [2]

## Источники

1. Microsoft 365 for enterprise overview. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-overview?view=o365-worldwide (проверено 2026-11-25; tier 3: official site)
2. How to check Microsoft 365 service health. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health?view=o365-worldwide (проверено 2026-11-25; tier 3: official site)
3. Exchange Online service description. Microsoft Learn. https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-service-description (проверено 2026-11-25; tier 3: official site)
4. Post Incident Report for Microsoft 365 (EX1550543 / MO1550821, Public Copy). Microsoft Corporation (hosted by 365fanatic.com). опубликовано 2026-11-20. https://www.365fanatic.com/wp-content/uploads/2026/11/postincidentreport-mo1550821.pdf (проверено 2026-11-25; tier 2: academic or news)
5. Microsoft declares 'Code Red' after its worst email outage, Reuters reports. The Next Web. опубликовано 2026-11-24. https://thenextweb.com/news/microsoft-code-red-exchange-online-outage-memos-reuters (проверено 2026-11-25; tier 2: academic or news)
6. Microsoft declares a Code Red in response to worst ever outage. 9to5Mac. опубликовано 2026-11-25. https://9to5mac.com/2026/11/25/microsoft-declares-a-code-red-in-response-to-worst-ever-outage/ (проверено 2026-11-25; tier 2: academic or news)
7. Microsoft declares 'Code Red' after historic outage, internal memos show: Reuters exclusive. CTV News (Reuters). опубликовано 2026-11-24. https://www.ctvnews.ca/sci-tech/article/microsoft-declares-code-red-after-historic-outage-internal-memos-show-reuters-exclusive/ (проверено 2026-11-25; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Microsoft 365." Версия 4f95966c, 2026-11-25. https://mimirwiki.com/ru/wiki/microsoft-365
