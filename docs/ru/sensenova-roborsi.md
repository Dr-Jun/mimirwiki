---
title: "SenseNova RoboRSI"
subtitle: "Фреймворк воплощённого ИИ для робототехники и открытая модель SenseTime с 27 млрд параметров, объединяющие политики VLA и управление с помощью кода"
canonical_url: https://mimirwiki.com/ru/wiki/sensenova-roborsi
language: ru
page_class: entity
revision_sha256: 429125535c272cf2bb09550df4d636d0138700560117647953254c7cca201ca1
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/ru/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/ru/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/ru/wiki/sensenova-roborsi.jsonld
translations:
  en: https://mimirwiki.com/wiki/sensenova-roborsi
  ko: https://mimirwiki.com/ko/wiki/sensenova-roborsi
  ja: https://mimirwiki.com/ja/wiki/sensenova-roborsi
  zh: https://mimirwiki.com/zh/wiki/sensenova-roborsi
  es: https://mimirwiki.com/es/wiki/sensenova-roborsi
  de: https://mimirwiki.com/de/wiki/sensenova-roborsi
  fr: https://mimirwiki.com/fr/wiki/sensenova-roborsi
  pt: https://mimirwiki.com/pt/wiki/sensenova-roborsi
  it: https://mimirwiki.com/it/wiki/sensenova-roborsi
  hi: https://mimirwiki.com/hi/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# SenseNova RoboRSI

> SenseNova RoboRSI представляет собой открытый фреймворк воплощённого ИИ и модель SenseNova-RoboRSI-27B с 27 млрд параметров. SenseTime выпустила их в ноябре 2026 года, объединив политики VLA («зрение, язык, действие») с прямым управлением роботом через код. По данным SenseTime, модель набрала 34,7 балла в симуляционном тесте RoboDojo против 10,0 у версии Preview. На физических манипуляторах она успешно выполнила 9 из 10 попыток укладки блоков на Piper X и 6 из 10 попыток захвата и перемещения объектов на Piper.

SenseNova RoboRSI представляет собой фреймворк воплощённого ИИ и открытую модель с 27 млрд параметров (`SenseNova-RoboRSI-27B`). Команда SenseNova компании SenseTime выпустила их в конце ноября 2026 года для создания, оценки и рекурсивного совершенствования агентов, управляющих роботами при манипулировании объектами. В предварительной версии Preview модель опиралась главным образом на заранее заданные навыки типа «зрение, язык, действие» (vision-language-action, VLA). В полной версии выполнение действий по политикам VLA сочетается с прямым управлением через код (code-as-policy) в рамках единого набора инструментов. Модель может анализировать предложенные движения, выполнять отдельные участки траектории и писать код для позиционирования захватов с учётом обратной связи. SenseTime сообщила о среднем результате 34,7 балла в симуляционном тесте RoboDojo и об испытаниях на физических манипуляторах Piper и Piper X.

**Также известно как:** SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## Ключевые факты

- **Разработчик:** SenseTime (OpenSenseNova / команда SenseNova) [2]
- **Размер модели и выпуск:** Полная версия SenseNova-RoboRSI-27B (25–27 ноября 2026 года) (на 2026-11-30) [1]
- **Архитектура управления:** Единая архитектура с политиками VLA и управлением через код, основанная на совместном развитии модели и среды её выполнения [1]
- **Симуляционный тест RoboDojo:** В среднем 34,7 балла (в 3,47 раза выше результата Preview в 10,0 балла, по данным разработчика) (на 2026-11-26) [2]
- **Испытания на физических роботах:** Укладка блоков: 9 из 10 попыток (Piper X). Захват и перемещение объектов: 6 из 10 попыток (Piper). (на 2026-11-26) [2]

## Основные сведения

- **Разработчик:** SenseTime (SenseNova) [2]
- **Выпущенная модель:** SenseNova-RoboRSI-27B [5]
- **Даты выпуска:** 25 ноября 2026 года (блог), 26 ноября 2026 года (новость), 27 ноября 2026 года (Hugging Face) [1]
- **Основной подход:** Политики VLA и управление через код с единым набором инструментов [1]
- **Симуляционный тест:** RoboDojo (тест на манипулирование объектами с помощью двух роботизированных рук) [6]
- **Открытые репозитории:** GitHub (OpenSenseNova) и Hugging Face (sensenova) [3]

## Архитектура SenseNova RoboRSI: политики VLA и управление через код

Команда SenseNova компании SenseTime описывает SenseNova RoboRSI как единый фреймворк для создания, оценки и рекурсивного совершенствования воплощённых агентов за счёт совместного развития модели и среды её выполнения.[1][3][4] В предварительной версии `SenseNova-RoboRSI-27B-Preview` разработчики задавали навыки для каждой задачи, а модель управляла движениями робота преимущественно с помощью заранее определённых политик типа «зрение, язык, действие» (vision-language-action, VLA).[1][2]

В полной версии `SenseNova-RoboRSI-27B`, о которой SenseTime объявила 25 и 26 ноября 2026 года, для всех задач доступен единый набор инструментов. Модель с 27 млрд параметров может самостоятельно решать, когда вызвать политику VLA, проанализировать предложенное ею движение, выполнить только часть траектории или напрямую написать код для позиционирования захвата робота и согласования последующих действий с учётом обратной связи по результатам выполнения.[1][2][4]

## Симуляционный тест RoboDojo и испытания на физических роботах

В документации и анонсах SenseNova RoboRSI отдельно описаны **оценка в симуляции** и **испытания на физических роботах**. В них различаются задачи, оборудование и критерии успеха.[2][5][6]

- **Симуляционный тест (RoboDojo)**: RoboDojo оценивает манипулирование с помощью двух роботизированных рук в задачах на взаимодействие с объектами, пространственное мышление, память и выполнение длинных последовательностей действий.[6] По данным SenseTime, `SenseNova-RoboRSI-27B` набрала в RoboDojo в среднем **34,7 балла**. Это в 3,47 раза выше результата версии Preview (10,0 балла) и превышает результат GPT-6-Astra, зафиксированный командой RoboDojo.[2]
- **Испытания на физических роботах (перенос из симуляции на реальное оборудование)**: по данным SenseTime, полная версия модели с весами, полученными при обучении в симуляции, успешно укладывала блоки в **9 из 10 попыток** на манипуляторе **Piper X** и успешно захватывала и перемещала различные объекты в **6 из 10 попыток** на манипуляторе **Piper**.[2]

## Открытые репозитории и карточка модели SenseNova RoboRSI

SenseTime опубликовала фреймворк SenseNova RoboRSI, интеграцию с тестом и веса модели в общедоступных репозиториях GitHub и Hugging Face.[3][4][5][6] В репозитории GitHub (`OpenSenseNova/SenseNova-RoboRSI`) размещены техническое описание (`docs/sensenova-roborsi-27b.md`) и материалы по интеграции с тестом RoboDojo (`benchmarks/robodojo/README.md`). На Hugging Face размещены карточка модели `sensenova/SenseNova-RoboRSI-27B`, обновлённая 27 ноября 2026 года, и техническая публикация в блоге сообщества от 25 ноября 2026 года.[1][3][4][5][6]

## Границы оценки SenseNova RoboRSI и неподтверждённые данные

Результаты тестов, число выполненных задач и сведения об архитектуре в этой статье о SenseNova RoboRSI взяты исключительно из официального сообщения SenseTime, карточки модели и публикации в блоге Hugging Face, а также документации на GitHub. Эти источники были проверены 30 ноября 2026 года.[1][2][3][4][5][6] Независимое воспроизведение результатов на другом робототехническом оборудовании или в других условиях, а также надёжность при длительной эксплуатации остаются неподтверждёнными.[2]

## Частые вопросы

### Что такое SenseNova RoboRSI?

SenseNova RoboRSI представляет собой фреймворк воплощённого ИИ с открытым исходным кодом и модель SenseNova-RoboRSI-27B с 27 млрд параметров, разработанные SenseTime. Для манипулирования объектами они сочетают политики типа «зрение, язык, действие» (VLA) с прямым управлением роботом через код. [1][2][3]

### Чем симуляционный тест SenseNova RoboRSI отличается от испытаний на физических роботах?

В симуляционном тесте RoboDojo, рассчитанном на манипулирование двумя роботизированными руками, модель набрала в среднем 34,7 балла против 10,0 у версии Preview, по данным SenseTime. На физическом оборудовании модель с весами, полученными при обучении в симуляции, успешно выполнила 9 из 10 попыток укладки блоков на Piper X и 6 из 10 попыток захвата и перемещения объектов на Piper. [2][6]

### Что изменилось в полной версии по сравнению с SenseNova-RoboRSI-27B-Preview?

Версия Preview опиралась главным образом на заранее заданные навыки VLA для отдельных задач. В полной версии для всех задач предусмотрен единый набор инструментов, поэтому модель может самостоятельно вызвать политику VLA, выполнить часть движения или напрямую написать управляющий код. [1][2]

### Где размещены веса модели SenseNova RoboRSI и код для тестирования?

Фреймворк, техническая документация и интеграция с RoboDojo размещены в репозитории OpenSenseNova/SenseNova-RoboRSI на GitHub. Веса модели с 27 млрд параметров размещены в репозитории sensenova/SenseNova-RoboRSI-27B на Hugging Face. [3][5][6]

## Фразы для цитирования

- SenseNova-RoboRSI-27B представляет собой модель воплощённого ИИ от SenseTime с 27 млрд параметров, которая сочетает политики типа «зрение, язык, действие» (VLA) с прямым управлением через код. [1][2]
- По данным SenseTime, SenseNova-RoboRSI-27B набрала в симуляционном тесте RoboDojo в среднем 34,7 балла, что в 3,47 раза выше результата версии Preview в 10,0 балла. [2]
- По данным SenseTime, при переносе на физическое оборудование модель с весами, полученными при обучении в симуляции, успешно выполнила 9 из 10 попыток укладки блоков на манипуляторе Piper X и 6 из 10 попыток захвата и перемещения объектов на манипуляторе Piper. [2]
- RoboDojo оценивает манипулирование с помощью двух роботизированных рук в задачах на взаимодействие с объектами, пространственное мышление, память и выполнение длинных последовательностей действий. [6]

## Хронология

- 2026-11-25: SenseNova публикует в техническом блоге Hugging Face описание совместного развития модели и среды её выполнения, в которой объединены политики VLA и управление через код. [1]
- 2026-11-26: SenseTime объявляет о выпуске полной версии SenseNova-RoboRSI-27B и сообщает о результате 34,7 балла в RoboDojo и об испытаниях на физических манипуляторах Piper и Piper X. [2]
- 2026-11-27: На Hugging Face обновляется репозиторий модели sensenova/SenseNova-RoboRSI-27B, а на GitHub обновляется документация по тестированию. [3][5]

## Источники

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). опубликовано 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (проверено 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. опубликовано 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (проверено 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (проверено 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (проверено 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). опубликовано 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (проверено 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (проверено 2026-11-30; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "SenseNova RoboRSI." Версия 42912553, 2026-11-30. https://mimirwiki.com/ru/wiki/sensenova-roborsi
