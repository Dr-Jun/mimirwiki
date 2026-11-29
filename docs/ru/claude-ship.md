---
title: "Claude Ship"
subtitle: "Набор агентов Anthropic для проверки, исправления и утверждения запросов на слияние (pull request) на GitHub"
canonical_url: https://mimirwiki.com/ru/wiki/claude-ship
language: ru
page_class: entity
revision_sha256: 6ad69beab675b5fd814e16c7c633b6f7c6553729fdb52c460f6cff56e048bce6
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ru/wiki/claude-ship.md
  txt: https://mimirwiki.com/ru/wiki/claude-ship.txt
  json: https://mimirwiki.com/ru/wiki/claude-ship.json
  jsonld: https://mimirwiki.com/ru/wiki/claude-ship.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-ship
  ko: https://mimirwiki.com/ko/wiki/claude-ship
  ja: https://mimirwiki.com/ja/wiki/claude-ship
  zh: https://mimirwiki.com/zh/wiki/claude-ship
  es: https://mimirwiki.com/es/wiki/claude-ship
  de: https://mimirwiki.com/de/wiki/claude-ship
  fr: https://mimirwiki.com/fr/wiki/claude-ship
  pt: https://mimirwiki.com/pt/wiki/claude-ship
  it: https://mimirwiki.com/it/wiki/claude-ship
  hi: https://mimirwiki.com/hi/wiki/claude-ship
  ar: https://mimirwiki.com/ar/wiki/claude-ship
---

# Claude Ship

> Claude Ship  -  набор Anthropic из трёх агентов для запросов на слияние на GitHub, доступный для планов Claude Team и Enterprise: Code Review (общедоступен), PR Steward (публичная бета) и Claude Approvals (публичная бета). Анонсирован 2026-11-23, он автоматизирует результаты код-ревью, коммиты с исправлениями и проверки утверждения по политикам, оставляя обеспечение правил слияния настройкам репозитория и правилам GitHub.

Claude Ship  -  набор ИИ-агентов, разработанных Anthropic для проверки запросов на слияние (pull request) на GitHub, отправки исправлений в них и оценки политик утверждения. Анонсирован 2026-11-23, Claude Ship объединяет три агента: Code Review (общедоступен с 2026-10-15), PR Steward (публичная бета) и Claude Approvals (публичная бета). Claude Ship доступен для планов Claude Team и Enterprise и работает совместно с настройками репозитория и средствами защиты веток (branch protection) или правилами (rulesets) GitHub.

**Также известно как:** агенты Claude Ship, /ship

## Ключевые факты

- **Разработчик:** Anthropic [1]
- **Дата анонса:** 2026-11-23 [1]
- **Статус компонентов:** Code Review: общедоступен; PR Steward и Claude Approvals: публичная бета (на 2026-11-24) [1]
- **Подходящие планы:** Планы Claude Team и Enterprise на GitHub (на 2026-11-24) [4]

## Основные сведения

- **Разработчик:** Anthropic [1]
- **Анонсирован:** 2026-11-23 [1]
- **Компоненты:** Code Review, PR Steward, Claude Approvals [4]
- **Статус Code Review:** Общедоступен (с 2026-10-15; исследовательский предпросмотр с 2026-03-09) (на 2026-11-24) [3]
- **Статус PR Steward:** Публичная бета (на 2026-11-24) [5]
- **Статус Claude Approvals:** Публичная бета (на 2026-11-24) [6]
- **Платформа:** GitHub (github.com; GitHub Enterprise Server поддерживается для Code Review и PR Steward) (на 2026-11-24) [5]
- **Планы:** Claude Team и Enterprise (на 2026-11-24) [4]
- **Модель оплаты:** Оплата по использованию токенов; у Claude Approvals нет базовой платы, но классификаторы политик и запускаемые ими Code Review оплачиваются по токенам (на 2026-11-24) [1]
- **Точка входа в CLI:** Команда /ship в Claude Code [4]

## Обзор Claude Ship и история выпусков

Claude Ship  -  набор агентов от [Anthropic](https://mimirwiki.com/ru/wiki/anthropic), предназначенный для того, чтобы проводить запросы на слияние GitHub через проверку, исправления и проверку утверждения по политикам.[1][4] Anthropic анонсировала Claude Ship 2026-11-23, объединив существующий продукт Code Review с двумя новыми агентами в публичной бете: PR Steward и Claude Approvals.[1] Независимые технологические издания TechCrunch и The Verge сообщили о запуске в тот же день.[11][12]

Code Review появился раньше общего запуска Claude Ship: Anthropic представила Code Review в исследовательском предпросмотре для организаций Team и Enterprise 2026-03-09 и объявила о общей доступности (general availability) 2026-10-15.[2][3] По состоянию на 2026-11-24 Code Review общедоступен, тогда как PR Steward и Claude Approvals остаются в публичной бете без объявленной даты общей доступности.[1][5][6] Разработчики также могут вызвать `/ship` в Claude Code для отдельных запросов на слияние, чтобы отправить изменения, открыть запрос на слияние, запустить проверку и ответить на замечания и упавшие проверки.[1][4]

## Агенты Claude Ship и порядок работы с запросами на слияние

Claude Ship распределяет обработку запросов на слияние между тремя агентами, которые могут работать автоматически в настроенных репозиториях.[1][4]

- **Code Review** проверяет запрос на слияние в контексте окружающей кодовой базы с помощью нескольких агентов, работающих параллельно, проверяет найденные проблемы, чтобы отфильтровать ложные срабатывания, ранжирует их по степени серьёзности и публикует общий комментарий и встроенные комментарии у затронутых строк.[2][4] Администраторы могут выбрать для каждого репозитория уровень проверки `Quick`, `Standard` (по умолчанию) или `Deep`.[3] Anthropic заявила при общей доступности, что большинство проверок завершалось за 6-10 минут, тогда как в период исследовательского предпросмотра на это уходило примерно 20 минут.[2][3] По данным Anthropic, в команде Claude Code число слитых запросов на слияние более чем удвоилось с июня по сентябрь 2026 года, при этом доля откатов снизилась более чем на 40%.[1]
- **PR Steward** отслеживает открытые запросы на слияние в облачной сессии и отправляет коммиты для устранения упавших проверок CI, вызванных затронутым кодом, конфликтов слияния, замечаний ревьюеров-людей или инструментов проверки, таких как Code Review, и проверки Claude Approvals.[1][5] После каждой отправки PR Steward публикует комментарий с описанием изменений и способом их отмены.[1] Разработчики могут направлять PR Steward, написав в комментарии `@claude` с инструкциями, или остановить его, написав `@claude stop` либо удалив метку `claude-pr-steward-watching`.[1][5] По умолчанию PR Steward пропускает черновики запросов на слияние, запросы из форков, запросы, открытые ботами, и авторов без права записи.[5] В документации продукта указано, что PR Steward не предназначен для утверждения или слияния запросов на слияние.[4][5]
- **Claude Approvals** оценивает запросы на слияние по файлу политик репозитория, хранящемуся в `.claude/approvals.yml`, и добавляет проверку статуса `Claude Approvals`, которая показывает, кто ещё должен дать утверждение.[6] Правила политики могут задавать шаблоны путей к файлам, требуемое количество утверждений людей (seats), то, может ли Claude только комментировать или также выдавать утверждающий отзыв, а также условия, основанные на фактах запроса на слияние или на классификаторах на естественном языке.[1][6] Условия не могут читать результаты CI, поэтому проверки CI должны оставаться отдельными обязательными проверками в GitHub.[6] Anthropic рекомендует начинать с политик в режиме `observe`, при котором проверка сообщает, что решила бы политика, но не блокирует слияния.[1][6]

## Claude Ship и механизмы управления слиянием в GitHub

Claude Ship полагается на настройки репозитория и механизмы управления GitHub, чтобы определить, что на самом деле может быть слито.[4] В документации Anthropic отмечается, что Claude Ship использует ИИ и может пропустить ошибки, уязвимости безопасности или другие проблемы, и рекомендует организациям использовать защиту веток, чтобы требовать нужные утверждения перед слиянием.[4]

В Claude Approvals проверка блокирует слияние только тогда, когда она настроена как обязательная проверка в GitHub, и обычно не блокирует слияние в режиме observe.[4][6] В документации также предупреждается, что запрос на слияние может быть слит без проверки другим человеком, если проверка не является обязательной, если правило позволяет автору занять единственное место (`seats: 1`) или задаёт `seats: 0`, если GitHub засчитывает утверждающий отзыв Claude в счёт единственного обязательного утверждения, или если правило позволяет Claude утверждать без предварительного прохождения Code Review.[6] Кроме того, добавление файла политики `.claude/approvals.yml` прекращает автоматические проверки Code Review для охваченных файлов, если только правило явно не перечисляет `claude/code_review`.[6]

Со стороны GitHub обеспечение слияния работает через функции платформы, такие как очереди слияния (merge queues) для запросов на слияние (общедоступны с 2023-07-12), правила обязательных ревьюеров в наборах правил репозитория (общедоступны с 2026-02-17, поддерживают утверждения командами и шаблоны путей с отрицанием `!`), и автоматический перенос классических правил защиты веток в наборы правил репозитория (выпущен 2026-08-11).[8][9][10]

## Доступность Claude Ship, настройка и оплата

По состоянию на 2026-11-24 Claude Ship доступен для репозиториев GitHub на планах Claude Team и Enterprise.[1][4] Владелец (Owner) организации в Claude включает Code Review и PR Steward в разделе «Настройки организации» > «Claude Ship» на claude.ai, подключает аккаунт GitHub и связывает приложение Claude GitHub App, установленное владельцем организации на GitHub. Проверки выполняются на инфраструктуре Anthropic, без добавления файлов рабочих процессов в репозитории.[5][7] Claude Approvals активируется, когда выполнены предварительные условия и пользователь с правом слияния добавляет `.claude/approvals.yml` в ветку по умолчанию, хотя Owner организации в Claude может отключить Approvals для всей организации.[1][6]

| Агент | Статус (по состоянию на 2026-11-24) | Среда GitHub | Исключения по соответствию требованиям |
| --- | --- | --- | --- |
| Code Review | Общедоступен | github.com и GitHub Enterprise Server | Нулевое хранение данных (Zero Data Retention), конфигурация HIPAA, CMEK |
| PR Steward | Публичная бета | github.com и GitHub Enterprise Server (порт 443) | Нулевое хранение данных (Zero Data Retention), конфигурация HIPAA, CMEK |
| Claude Approvals | Публичная бета | github.com (включая GitHub Enterprise Cloud) | Нулевое хранение данных (Zero Data Retention), конфигурация HIPAA, CMEK; не может быть запущен с FERPA или Access Transparency |

Использование Code Review и PR Steward оплачивается по токенам, а администраторы могут задать ежемесячные лимиты расходов.[1][5] Claude Approvals не имеет базовой платы, но за оценки классификаторов и Code Review, запущенные политикой, взимается плата за токены, в том числе в режиме observe.[1][6] Запуск `/ship` локально в Claude Code учитывается как обычное использование Claude Code.[1] В объявлении от 2026-11-23 Anthropic заявила, что подходящие организации Claude Enterprise могут получить не менее 10 000 долларов США в виде кредитов Claude Ship до 2027-01-15; кредиты действуют 30 дней после получения.[1]

## Частые вопросы

### Какие три агента входят в Claude Ship?

Claude Ship включает Code Review (общедоступен), PR Steward (публичная бета) и Claude Approvals (публичная бета). Code Review публикует результаты, ранжированные по серьёзности, PR Steward отправляет коммиты с исправлениями для упавших проверок, конфликтов и комментариев ревьюеров, а Claude Approvals оценивает запросы на слияние по файлу политики репозитория. [1][4]

### Может ли PR Steward утвердить или слить запрос на слияние в GitHub?

Нет. Документация Anthropic указывает, что PR Steward не предназначен для утверждения или слияния запросов на слияние, а командам нужно полагаться на защиту веток или наборы правил GitHub, чтобы требовать обязательные утверждения перед слиянием. [4][5]

### Как работает режим observe в Claude Approvals?

В режиме observe проверка Claude Approvals выполняется для запросов на слияние и показывает, что решила бы политика из `.claude/approvals.yml`, но не блокирует слияние. Оплата по токенам всё равно применяется к запускам классификаторов и Code Review, запущенным политикой в режиме observe. [1][6]

### Какие организации не могут использовать Claude Ship?

По состоянию на 2026-11-24 Claude Ship недоступен организациям, где включено нулевое хранение данных (Zero Data Retention), применена конфигурация HIPAA или используются ключи шифрования, управляемые клиентом (CMEK). Кроме того, Claude Approvals не может быть запущен в организациях с настройками FERPA или Access Transparency. [1][6]

## Фразы для цитирования

- Anthropic анонсировала Claude Ship 2026-11-23 для планов Claude Team и Enterprise на GitHub. [1]
- Code Review перешёл в исследовательский предпросмотр 2026-03-09 и стал общедоступным 2026-10-15. [2][3]
- По состоянию на 2026-11-24 PR Steward и Claude Approvals находятся в публичной бете. [5][6]
- PR Steward не предназначен для утверждения или слияния запросов на слияние. [4][5]
- Claude Approvals читает правила из файла политики `.claude/approvals.yml` в репозитории и не может читать результаты CI в условиях правил. [6]
- Использование Claude Ship оплачивается по токенам, включая оценки классификаторов и Code Review, запущенные политикой, в режиме observe. [1][6]

## Хронология

- 2026-03-09: Anthropic представляет Code Review для Claude Code в исследовательском предпросмотре для организаций Team и Enterprise. [2]
- 2026-10-15: Anthropic объявляет общую доступность Code Review с уровнями проверки репозитория Quick, Standard и Deep. [3]
- 2026-11-23: Anthropic анонсирует Claude Ship, объединяющий общедоступный Code Review с PR Steward и Claude Approvals в публичной бете. [1]

## Источники

1. Introducing Claude Ship. Anthropic. опубликовано 2026-11-23. https://claude.com/resources/articles/introducing-claude-ship (проверено 2026-11-24; tier 3: official site)
2. Bringing Code Review to Claude Code. Anthropic. опубликовано 2026-03-09. https://claude.com/resources/articles/code-review (проверено 2026-11-24; tier 3: official site)
3. Code Review is now generally available. Anthropic. опубликовано 2026-10-15. https://claude.com/resources/articles/code-review-is-now-generally-available (проверено 2026-11-24; tier 3: official site)
4. Claude Ship - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/claude-ship (проверено 2026-11-24; tier 3: official site)
5. PR Steward - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/pr-steward (проверено 2026-11-24; tier 3: official site)
6. Claude Approvals - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/approvals (проверено 2026-11-24; tier 3: official site)
7. Set up Code Review - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/code-review-setup (проверено 2026-11-24; tier 3: official site)
8. Required reviewer rule is now generally available. GitHub. опубликовано 2026-02-17. https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/ (проверено 2026-11-24; tier 3: official site)
9. Automatically migrate branch protection rules to repository rulesets. GitHub. опубликовано 2026-08-11. https://github.blog/changelog/2026-08-11-automatically-migrate-branch-protection-rules-to-repository-rulesets/ (проверено 2026-11-24; tier 3: official site)
10. Pull request merge queue is now generally available!. GitHub. опубликовано 2023-07-12. https://github.blog/changelog/2023-07-12-pull-request-merge-queue-is-now-generally-available/ (проверено 2026-11-24; tier 3: official site)
11. Anthropic launches Claude Ship, letting AI agents review, fix, and approve code changes. TechCrunch. опубликовано 2026-11-23. https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/ (проверено 2026-11-24; tier 2: academic or news)
12. Claude AI can review pull requests and ship fixes on its own now. The Verge. опубликовано 2026-11-23. https://www.theverge.com/ai-artificial-intelligence/1040134/anthropic-claude-ship-ai-pull-requests (проверено 2026-11-24; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Claude Ship." Версия 6ad69bea, 2026-11-24. https://mimirwiki.com/ru/wiki/claude-ship
