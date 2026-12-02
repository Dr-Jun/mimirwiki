---
title: "AWS Trainium"
subtitle: "Семейство специализированных ускорителей для обучения и инференса ИИ в центрах обработки данных, разработанное Amazon Web Services"
canonical_url: https://mimirwiki.com/ru/wiki/aws-trainium
language: ru
page_class: entity
revision_sha256: 96b85c450ef07662ae2e0a7e7c504bfaa8c64b3dc799bf1ca5665f437c4ffaa4
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/aws-trainium.md
  txt: https://mimirwiki.com/ru/wiki/aws-trainium.txt
  json: https://mimirwiki.com/ru/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/ru/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS Trainium

> Охватывая поколения Trn1, Trn2 и 3-нм поколение Trainium3 (масштабируемое до 144 чипов на один сервер Trn3 UltraServer), AWS Trainium программируется через AWS Neuron SDK с поддержкой PyTorch, JAX, HuggingFace и vLLM. 1 декабря 2026 года на конференции AWS re:Invent компания Amazon представила в ограниченном превью решение Trainium3SR, объединяющее Trainium3 для этапа prefill промпта со специализированным чипом на базе SRAM для декодирования токенов; по данным компании, на модели Amazon Ergo достигается до 2 200 выходных токенов в секунду. Amazon также заявила, что Trainium4 нацелен на 10-кратный рост вычислительной мощности по сравнению с Trainium3 перед планируемым запуском в 2027 году.

AWS Trainium представляет собой семейство специализированных ускорителей искусственного интеллекта для центров обработки данных, разработанное компанией Amazon Web Services (AWS) для задач обучения и инференса глубокого обучения в сервисах Amazon EC2 и Amazon Bedrock.

**Также известно как:** Trainium, Trainium3, Trainium3SR, Trainium4

## Ключевые факты

- **Разработчик:** Amazon Web Services (AWS) [1]
- **Масштаб Trn3 UltraServer:** До 144 3-нм чипов Trainium3 (362 FP8 PFLOPs) [4]
- **Анонс Trainium3SR:** 1 декабря 2026 года (сопутствующий SRAM-чип декодирования) [1]
- **Цель Trainium4:** 10x вычислений от Trainium3; запуск запланирован на 2027 год (на 2026-12-02) [1]
- **Программный стек:** AWS Neuron SDK (PyTorch, JAX, vLLM, NKI) [5]

## Основные сведения

- **Семейство продуктов:** AWS Trainium [1]
- **Разработчик:** Amazon Web Services (AWS) [1]
- **Категория:** Ускорители обучения и инференса ИИ для ЦОД [4]
- **Поколения:** Trn1, Trn2, Trainium3 (3 нм), Trainium3SR, Trainium4 [1]
- **Trn3 UltraServer:** До 144 чипов; NeuronSwitch-v1; 2 ТБ/с на чип [4]
- **Роль Trainium3SR:** Prefill на Trainium3 + декодирование на SRAM-чипе [1]
- **Прогноз по Trainium4:** 10x вычислений от Trainium3 (цель поставщика, 2027) [1]
- **SDK:** AWS Neuron SDK [5]

## Обзор AWS Trainium и портфель собственных чипов AWS

AWS Trainium представляет собой семейство специализированных ИИ-ускорителей Amazon Web Services, созданное для обучения и обслуживания крупномасштабных моделей машинного обучения и генеративного ИИ.[1][4] Наряду с процессорами общего назначения Graviton и чипами Nitro для безопасности и сетевых задач, Trainium входит в портфель собственных микросхем Amazon, годовой темп выручки которого, по сообщению компании, превысил 25 миллиардов долларов во втором квартале 2026 года.[1]

На протяжении нескольких поколений AWS развернула инстансы Trn1 (до 16 чипов Trainium и сеть 100 Гбит/с), серверы Trn2 UltraServer и серверы Trn3 UltraServer на базе первого 3-нм ИИ-чипа AWS, Trainium3.[4][6]

## AWS Trainium3 UltraServer и AWS Neuron SDK

Согласно документации AWS EC2, серверы Amazon EC2 Trn3 UltraServer масштабируются до 144 чипов Trainium3, обеспечивая до 362 FP8 PFLOPs, и соединяются через NeuronSwitch-v1 и NeuronLink-v4 с пропускной способностью 2 ТБ/с на чип с возможностью масштабирования в рамках EC2 UltraClusters 3.0.[4] AWS заявляет, что Trn3 UltraServer обеспечивают до 4,4 раза более высокую производительность, в 3,9 раза большую пропускную способность памяти и в 4 раза лучшую энергоэффективность на ватт по сравнению с Trn2 UltraServer.[4]

Рабочие нагрузки на Trainium выполняются через AWS Neuron SDK, который включает компилятор на базе открытого кода, среду выполнения, инструменты профилирования (Neuron Explorer) и интерфейс Neuron Kernel Interface (NKI) с нативной поддержкой PyTorch, JAX, HuggingFace Optimum Neuron и vLLM без переписывания кода.[4][5]

## Архитектура инференса AWS Trainium3SR и дорожная карта Trainium4

1 декабря 2026 года на конференции AWS re:Invent компания Amazon представила Trainium3SR в ограниченном превью для устранения узкого места пропускной способности памяти при генерации токенов.[1][2][3] В дезагрегированном стеке инференса Trainium3SR вычислительно интенсивный этап prefill промпта выполняет Trainium3, а этап декодирования берет на себя специализированный сопутствующий чип на базе встроенной SRAM-памяти, объединенные единой высокоскоростной сетью масштабирования и SDK.[1] Amazon сообщила, что ее модель с открытыми весами Amazon Ergo генерирует свыше 400 выходных токенов в секунду только на Trainium3 и до 2 200 выходных токенов в секунду в связке с Trainium3SR.[1][7]

В том же объявлении от 1 декабря Amazon заявила, что ускоритель следующего поколения Trainium4 нацелен на 10-кратное увеличение вычислительной мощности по сравнению с Trainium3 для обучения и инференса перед запланированным запуском в 2027 году (ожидается во второй половине 2027 года).[1]

## Неподтвержденные сведения о производительности и доступности AWS Trainium

Все сравнения производительности Trainium3, Trainium3SR (включая показатель 2 200 токенов в секунду для Amazon Ergo) и цель 10-кратного роста вычислений для Trainium4 по состоянию на 2 декабря 2026 года являются характеристиками или целевыми ориентирами, заявленными поставщиком.[1][4]

Независимые сторонние тесты Trainium3SR, даты общедоступности (GA), объемы поставок и публичные цены по запросу (on-demand) для Trainium3SR и Trainium4 остаются неподтвержденными.[1][2]

## Частые вопросы

### Как Trainium3 и Trainium3SR распределяют задачи инференса ИИ?

Trainium3 отвечает за вычислительно интенсивную фазу prefill (обработку входного промпта), тогда как специализированный чип на базе SRAM в составе Trainium3SR выполняет ограниченную пропускной способностью памяти фазу декодирования (генерацию выходных токенов) в рамках единого интегрированного стека. [1]

### Какую производительность сообщила Amazon для Trainium3SR?

Amazon сообщила, что модель Amazon Ergo выдает более 400 выходных токенов в секунду на одном Trainium3 и достигает до 2 200 выходных токенов в секунду при совместной работе с Trainium3SR. [1][7]

### Каков текущий статус AWS Trainium4?

1 декабря 2026 года Amazon заявила, что Trainium4 нацелен на 10-кратную вычислительную мощность относительно Trainium3 и запланирован к выходу в 2027 году, при этом серийное производство и общедоступность еще впереди. [1]

### Какие программные фреймворки работают с AWS Trainium?

Разработчики используют AWS Neuron SDK, который поддерживает PyTorch, JAX, HuggingFace Transformers и Optimum Neuron, vLLM, а также пользовательские ядра через Neuron Kernel Interface (NKI). [4][5]

## Фразы для цитирования

- Годовой темп выручки портфеля собственных чипов Amazon (Trainium, Graviton и Nitro) превысил 25 миллиардов долларов во втором квартале 2026 года. [1]
- Серверы Amazon EC2 Trn3 UltraServer масштабируются до 144 3-нм чипов Trainium3 (362 FP8 PFLOPs) с пропускной способностью NeuronLink-v4 2 ТБ/с на чип. [4]
- 1 декабря 2026 года Amazon представила Trainium3SR, объединив Trainium3 для этапа prefill со специализированным чипом на базе SRAM для декодирования. [1][2][3]
- Amazon сообщила, что модель Amazon Ergo достигает до 2 200 выходных токенов в секунду на Trainium3 и Trainium3SR совместно против более 400 токенов в секунду на одном Trainium3. [1][7]
- Amazon заявила, что Trainium4 нацелен на 10-кратную вычислительную мощность Trainium3 перед запланированным запуском в 2027 году. [1]

## Хронология

- 2026-Q2: Годовой темп выручки портфеля собственных чипов AWS (Trainium, Graviton, Nitro) превышает 25 миллиардов долларов. [1]
- 2026-12-01: Amazon представляет Trainium3SR (сопутствующий чип декодирования на базе SRAM) на AWS re:Invent и обновляет цель 10-кратной вычислительной мощности Trainium4 к 2027 году. [1][2][3]
- 2027: Запланированное окно запуска AWS Trainium4. [1]

## Источники

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). опубликовано 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (проверено 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. опубликовано 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (проверено 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). опубликовано 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (проверено 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (проверено 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (проверено 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (проверено 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). опубликовано 2026-12-01. https://www.aboutamazon.com/amazon-ergo (проверено 2026-12-02; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "AWS Trainium." Версия 96b85c45, 2026-12-02. https://mimirwiki.com/ru/wiki/aws-trainium
