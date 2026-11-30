---
title: "DeepSeek Harness"
subtitle: "Разработанная DeepSeek AI среда выполнения ИИ-агентов с открытым исходным кодом, подключаемыми модулями и экспериментальными коннекторами для мессенджеров"
canonical_url: https://mimirwiki.com/ru/wiki/deepseek-harness
language: ru
page_class: entity
revision_sha256: b91ccd9bf524253dc8b965ed26f04d7329db47b5276c5b58dfbc7bd9dcfe2908
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/ru/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/ru/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/ru/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  es: https://mimirwiki.com/es/wiki/deepseek-harness
  de: https://mimirwiki.com/de/wiki/deepseek-harness
  fr: https://mimirwiki.com/fr/wiki/deepseek-harness
  pt: https://mimirwiki.com/pt/wiki/deepseek-harness
  it: https://mimirwiki.com/it/wiki/deepseek-harness
  hi: https://mimirwiki.com/hi/wiki/deepseek-harness
  ar: https://mimirwiki.com/ar/wiki/deepseek-harness
---

# DeepSeek Harness

> DeepSeek Harness (dsh) представляет собой предварительную версию открытой среды выполнения ИИ-агентов от DeepSeek AI с архитектурой плагинов на базе Cordis. В выпуске dsh-v0.2.3-alpha.3 от 28 ноября 2026 года появились экспериментальные пакеты для обмена сообщениями через Feishu/Lark и QQ (@deepseek-ai/dsh-im и @deepseek-ai/dsh-im-bundle), управление коннекторами MCP и голосовые плагины.

DeepSeek Harness (`dsh`) представляет собой среду и фреймворк выполнения ИИ-агентов с открытым исходным кодом. Система разработана DeepSeek AI на базе Cordis по принципу «всё является плагином». Она распространяется через npm (`npx @deepseek-ai/dsh web`) и GitHub в виде предварительной версии для разработчиков и отделяет базовую языковую модель от среды выполнения сеансов агентов, коннекторов к инструментам и пользовательских интерфейсов. В предварительном выпуске `dsh-v0.2.3-alpha.3`, опубликованном 28 ноября 2026 года по UTC, появились экспериментальные плагины обмена мгновенными сообщениями (IM), голосовой ввод и синтез речи, встроенный предпросмотр документов Office и вкладка Connectors для серверов Model Context Protocol (MCP).

**Также известно как:** dsh, @deepseek-ai/dsh

## Ключевые факты

- **Разработчик:** DeepSeek AI [1]
- **Архитектура:** Среда выполнения на базе Cordis, построенная по принципу «всё является плагином» [1]
- **Последний предварительный выпуск:** dsh-v0.2.3-alpha.3 (выпущен 28 ноября 2026 года по UTC) (на 2026-11-30) [2]
- **Стадия разработки:** Предварительная версия для разработчиков (ожидаются изменения, нарушающие обратную совместимость) (на 2026-11-30) [1]
- **Локальный веб-интерфейс по умолчанию:** http://127.0.0.1:3080 при запуске командой npx @deepseek-ai/dsh web (на 2026-11-30) [1]

## Основные сведения

- **Название проекта:** DeepSeek Harness (dsh) [1]
- **Разработчик:** DeepSeek AI [1]
- **Фреймворк плагинов:** Cordis [1]
- **Требования к среде выполнения:** Node.js (npm / pnpm) [1]
- **Тег предварительного выпуска:** dsh-v0.2.3-alpha.3 (2026-11-28 UTC) [2]
- **Экспериментальные пакеты для обмена сообщениями:** @deepseek-ai/dsh-im, @deepseek-ai/dsh-im-bundle [3]
- **Документированные адаптеры для мессенджеров:** Feishu/Lark (описана настройка для использования), QQ (включён в пакет, отключён по умолчанию) [4]

## Архитектура DeepSeek Harness и её отделение от моделей

DeepSeek Harness (`dsh`) представляет собой среду выполнения агентов с открытым исходным кодом, разработанную DeepSeek AI на базе Cordis по принципу «всё является плагином».[1][6] В стеке ИИ DeepSeek Harness выполняет роль среды запуска агентов отдельно от базовой модели. Она запускает и обслуживает сеансы агентов, управляет деревьями файлов рабочих пространств и рабочими деревьями Git (worktrees), подключает внешние инструменты и серверы Model Context Protocol (MCP) и отображает интерфейсы сеансов, в том числе локальный веб-интерфейс и представления в настольном приложении.[1][2]

В репозитории прямо указано, что DeepSeek Harness находится на стадии предварительной версии для разработчиков и быстро меняется, в том числе с нарушением обратной совместимости.[1] При установленном Node.js локальный веб-интерфейс можно запустить по адресу `http://127.0.0.1:3080` командой `npx @deepseek-ai/dsh web` (параметр `--no-open` отключает автоматическое открытие браузера). Для сборки и запуска из исходного кода нужно последовательно выполнить `pnpm install`, `pnpm run build` и `pnpm dsh web`.[1]

## Возможности выпуска DeepSeek Harness v0.2.3-alpha.3

Предварительный выпуск `dsh-v0.2.3-alpha.3` (коммит `841f76d`), опубликованный 28 ноября 2026 года по UTC, добавил несколько плагинов и обновил рабочие процессы.[2][5] В примечаниях к выпуску указаны голосовой ввод с облачным распознаванием речи DeepSeek, экспериментальный плагин озвучивания завершённых ответов ассистента с помощью синтеза речи DeepSeek, экспериментальный плагин встроенного предпросмотра документов Office в настольном приложении и экспериментальный плагин обмена мгновенными сообщениями (IM) для запуска задач агентов и получения ответов в групповых и личных чатах.[2]

В том же выпуске на странице управления плагинами появилась вкладка Connectors для установки официальных коннекторов, а также для настройки и проверки пользовательских серверов MCP. Расширились возможности ввода для субагентов (переключение моделей и прикрепление изображений), появилась возможность добавлять изменения в индекс и создавать коммиты в связанных рабочих деревьях Git, а также появилась единая поддержка проверки запросов на слияние в GitHub (pull requests) и GitLab (merge requests).[2]

## Экспериментальные пакеты и адаптеры DeepSeek Harness для обмена сообщениями

В версии с тегом `dsh-v0.2.3-alpha.3` экспериментальная подсистема обмена сообщениями DeepSeek Harness разделена на два документированных пакета: `@deepseek-ai/dsh-im` и `@deepseek-ai/dsh-im-bundle`.[3][4] `@deepseek-ai/dsh-im` представляет собой серверный компонент обмена сообщениями, независимый от конкретного мессенджера. Он допускает чаты по заданным правилам, сохраняет принятые сообщения с порядковыми номерами отдельно для каждого чата, передаёт сообщения в обслуживаемые сеансы агентов через цепочку обработчиков `im/message`, управляет надёжной доставкой во входящие и подтверждениями публикации исходящих сообщений, а также предоставляет инструменты `im_*`.[3]

`@deepseek-ai/dsh-im-bundle` объединяет этот компонент с ядром Satori IM, адаптерами Feishu/Lark и QQ и командами чата с префиксом `/`, которые подключают допущенные чаты к общему постоянному сеансу агента.[4] Согласно документации, пакет устанавливается отдельно и требует приложения Feishu и постоянного локального хранилища. Списки разрешённых отправителей и права записи задаются через изменения профиля (profile patch). Адаптер QQ входит в пакет и по умолчанию отключён.[4]

## Источники сведений о DeepSeek Harness и неподтверждённые детали

Описанные в статье возможности DeepSeek Harness изложены на основе общедоступного репозитория GitHub, примечаний к выпуску `dsh-v0.2.3-alpha.3`, файлов README экспериментальных пакетов и официальной страницы DeepSeek Harness. Эти источники проверены 30 ноября 2026 года.[1][2][3][4][5][6] Пока не подтверждены сроки стабилизации продукта для общедоступного выпуска, долгосрочная поддержка адаптеров мессенджеров за пределами описанного эксперимента и результаты независимой длительной проверки надёжности в производственной среде.[1][4]

## Частые вопросы

### Чем различаются модель ИИ, DeepSeek Harness и экспериментальные плагины обмена сообщениями?

Модель ИИ формирует рассуждения и генерирует текст. DeepSeek Harness служит средой выполнения на базе Cordis и управляет сеансами агентов, рабочими пространствами и инструментами MCP. Экспериментальные пакеты @deepseek-ai/dsh-im и @deepseek-ai/dsh-im-bundle подключают разрешённые чаты к этим сеансам. [1][2][3][4]

### Как запустить DeepSeek Harness локально?

При установленном Node.js команда npx @deepseek-ai/dsh web запускает локальный веб-интерфейс по адресу http://127.0.0.1:3080. Также можно клонировать репозиторий GitHub и последовательно выполнить pnpm install, pnpm run build и pnpm dsh web. [1]

### Какие мессенджеры описаны в документации @deepseek-ai/dsh-im-bundle?

В версии с тегом dsh-v0.2.3-alpha.3 пакет @deepseek-ai/dsh-im-bundle включает ядро Satori IM с адаптерами Feishu/Lark и QQ. Для Feishu требуются приложение Feishu и постоянное локальное хранилище. Адаптер QQ входит в пакет и по умолчанию отключён. [4]

### Считается ли DeepSeek Harness стабильным для использования в производственной среде?

Нет. В репозитории DeepSeek Harness обозначен как предварительная версия для разработчиков, которая быстро меняется с нарушением обратной совместимости. Пакет для мессенджеров имеет экспериментальный статус и по умолчанию не устанавливается. [1][4]

## Фразы для цитирования

- DeepSeek Harness (dsh) представляет собой среду выполнения ИИ-агентов с открытым исходным кодом, созданную DeepSeek AI на базе архитектуры плагинов Cordis. [1]
- Команда npx @deepseek-ai/dsh web по умолчанию запускает веб-интерфейс DeepSeek Harness по адресу http://127.0.0.1:3080. [1]
- Предварительный выпуск dsh-v0.2.3-alpha.3 от 28 ноября 2026 года по UTC добавил экспериментальный обмен мгновенными сообщениями, голосовой ввод, синтез речи, предпросмотр документов Office в настольном приложении и вкладку Connectors для серверов MCP. [2]
- @deepseek-ai/dsh-im представляет собой независимый от мессенджера серверный компонент, который допускает чаты по правилам, хранит сообщения с порядковыми номерами отдельно для каждого чата, обеспечивает сохранность подтверждений и обслуживает сеансы агентов. [3]
- @deepseek-ai/dsh-im-bundle представляет собой отдельно устанавливаемый экспериментальный пакет, который объединяет ядро Satori IM, адаптер Feishu/Lark и отключённый по умолчанию адаптер QQ. [4]

## Хронология

- 2026-11-28: DeepSeek AI публикует предварительный выпуск dsh-v0.2.3-alpha.3 с экспериментальными плагинами обмена сообщениями, вкладкой Connectors для MCP, голосовыми функциями и предпросмотром документов Office. [2][5]

## Источники

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (проверено 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). опубликовано 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (проверено 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (проверено 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (проверено 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (проверено 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (проверено 2026-11-30; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "DeepSeek Harness." Версия b91ccd9b, 2026-11-30. https://mimirwiki.com/ru/wiki/deepseek-harness
