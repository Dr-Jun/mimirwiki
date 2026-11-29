---
title: "Расширение памяти GPU на базе SSD"
subtitle: "Архитектура, которая расширяет эффективную память GPU за пределы HBM с помощью высокоскоростных NVMe SSD и программного обеспечения для гранулярного доступа к данным"
canonical_url: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
language: ru
page_class: concept
revision_sha256: 4f5dcc432c1cd8f2e44dcd239ebbf5b6a2de034a00e6468e651a4e0ad1027c28
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

# Расширение памяти GPU на базе SSD

> Расширение памяти GPU на базе SSD увеличивает эффективный объем памяти GPU сверх памяти с высокой пропускной способностью (HBM), позволяя GPU обращаться к гранулярным данным, хранящимся на высокоскоростных NVMe SSD. В конце ноября 2026 года Kioxia и NVIDIA продемонстрировали проект на стойке NVIDIA GB200 NVL72: 144 SSD Kioxia XD8 ёмкостью 7,68 ТБ (около 1,1 ПБ необработанной ёмкости) и программное обеспечение NVIDIA SCADA, нацеленное на 2 триллиона векторов.

Расширение памяти GPU на базе SSD (SSD-backed GPU memory expansion)  -  это архитектура систем хранения и памяти в дата-центрах, при которой большие наборы данных для ИИ размещаются на высокоскоростных твердотельных накопителях NVMe (SSD), к которым GPU обращаются напрямую. Это позволяет увеличить эффективный объем памяти сверх ограничений памяти с высокой пропускной способностью (HBM) без её замены. В региональных анонсах от 25–27 ноября 2026 года (Северная Америка, Япония и Европа) компании Kioxia и NVIDIA сообщили о демонстрационном проекте (proof-of-concept) уровня стойки: стойка NVIDIA GB200 NVL72 (18 серверных узлов), 144 SSD NVMe Kioxia XD8 Series ёмкостью 7,68 ТБ каждый в форм-факторе E1.S, общей необработанной (raw) ёмкостью около 1,1 ПБ, а также программное обеспечение NVIDIA SCADA (Scaled Accelerated Data Access), поддерживающее гранулярный доступ блоками по 512 байт, нацеленное на базу данных из 2 триллионов векторов.

**Также известно как:** Память GPU на базе SSD, Расширение памяти GPU на основе SSD

## Ключевые факты

- **Платформа стойки для демонстрации:** NVIDIA GB200 NVL72 (18 серверных узлов) (на 2026-11-26) [1]
- **Необработанная ёмкость SSD:** Около 1,1 ПБ (144 × Kioxia XD8 7,68 ТБ E1.S NVMe SSD) (на 2026-11-26) [1]
- **Программный слой и гранулярность:** NVIDIA SCADA (Scaled Accelerated Data Access); гранулярный доступ по 512 байт (на 2026-11-27) [5]
- **Масштаб, заявленный производителем:** Потенциальная обработка базы данных из 2 триллионов векторов (на 2026-11-26) [1]

## Основные сведения

- **Тип архитектуры:** Уровень эффективной памяти GPU, расширенный за счет NVMe SSD [1]
- **Компании-участники:** Kioxia Corporation и NVIDIA [1]
- **Стоечная система:** NVIDIA GB200 NVL72 (18 серверных узлов) [4]
- **Аппаратное обеспечение SSD:** 144 SSD NVMe Kioxia XD8 Series ёмкостью 7,68 ТБ в форм-факторе EDSFF E1.S (около 1,1 ПБ необработанной ёмкости) [6]
- **Программная платформа:** NVIDIA SCADA (Scaled Accelerated Data Access) / инициатива Storage-Next [1]
- **Роль по отношению к HBM:** Дополняет ограничения ёмкости HBM; не заменяет установленную HBM [5]

## Зачем системам ИИ расширять память GPU за пределы HBM

Современные серверы ИИ сочетают GPU с памятью с высокой пропускной способностью (HBM), физическая ёмкость которой ограничивает объем данных, которые стойка может хранить непосредственно в памяти.[1][5] По мере роста наборов данных для ИИ и баз векторных данных обработка только средствами HBM вынуждает разбивать нагрузки на более мелкие части и многократно перемещать их между памятью GPU и более медленными уровнями хранения.[1]

Расширение памяти GPU на базе SSD устраняет это узкое место: высокоплотные корпоративные флэш-накопители NVMe объединяются с программным обеспечением для гранулярного доступа GPU к данным. Так SSD могут принимать на себя объемные части рабочего набора данных, а HBM продолжает обслуживать потребности вычислительной памяти со сверхвысокой скоростью.[1][5]

## Что означает показатель 1,1 ПБ в демонстрационном проекте Kioxia и NVIDIA в ноябре 2026 года

В период с 25 по 27 ноября 2026 года Kioxia опубликовала региональные пресс-релизы: для Северной Америки (25 ноября), Японии (26 ноября) и Европы (27 ноября). В них описывался единый совместный демонстрационный проект с NVIDIA в рамках инициативы NVIDIA Storage-Next.[1][2][3]

| Компонент проекта | Характеристика | Важное уточнение |
| --- | --- | --- |
| Архитектура стойки | NVIDIA GB200 NVL72 (18 серверных узлов) | Платформа ИИ-серверов уровня стойки |
| Массив SSD | 144 × Kioxia XD8 Series 7,68 ТБ E1.S NVMe SSD | ~1,1 ПБ  -  это необработанная ёмкость SSD, а не установленная HBM |
| ПО доступа | NVIDIA SCADA (Scaled Accelerated Data Access) | Поддерживает гранулярные запросы данных по 512 байт |
| Целевая нагрузка | База данных из 2 триллионов векторов | Заявленный производителем потенциальный масштаб обработки |

Ёмкость около 1,1 ПБ представляет собой суммарную необработанную ёмкость 144 SSD NVMe форм-фактора EDSFF E1.S (разработаны по спецификациям OCP Datacenter NVMe SSD, до 7,68 ТБ на накопитель), а не установленную память HBM.[1][5][6]

## NVIDIA SCADA и гранулярный доступ GPU по 512 байт

Традиционные пути доступа к хранилищу читают крупные блоки, что расходует пропускную способность, когда нагрузкам ИИ нужны очень мелкие записи.[5] По данным Kioxia и TrendForce, библиотека NVIDIA Scaled Accelerated Data Access (SCADA) позволяет GPU напрямую запрашивать данные у NVMe SSD шагом 512 байт, извлекая только необходимые фрагменты для больших баз векторных данных и аналогичных интенсивных по знаниям нагрузок ИИ.[1][5]

## Непроверенный статус: задержки и коммерциализация по состоянию на ноябрь 2026 года

По состоянию на 28 ноября 2026 года совместная работа Kioxia и NVIDIA представлена как демонстрационный проект. Данные о задержках в промышленной эксплуатации, сквозных тестах прикладных приложений и сроках коммерческой доступности не раскрыты.[1][5]

## Частые вопросы

### Что такое расширение памяти GPU на базе SSD?

Это архитектура, которая сочетает корпоративные SSD NVMe с программным обеспечением для гранулярного доступа GPU к данным, чтобы расширить эффективное пространство наборов данных, доступное стойке GPU, за пределы ограничений ёмкости HBM. [1][5]

### Какая ёмкость подразумевается под 1,1 ПБ в демонстрации Kioxia и NVIDIA?

Примерно 1,1 ПБ  -  это необработанная флэш-ёмкость 144 SSD Kioxia XD8 Series ёмкостью 7,68 ТБ (формат E1.S NVMe), установленных в стойку NVIDIA GB200 NVL72. Это не установленная память HBM, и она не устраняет необходимость в HBM. [1][5][6]

### Как NVIDIA SCADA обращается к данным на SSD?

Библиотека программного обеспечения NVIDIA Scaled Accelerated Data Access (SCADA) позволяет GPU отправлять гранулярные запросы данных по 512 байт к SSD NVMe, поэтому извлекаются только нужные части больших наборов данных, например баз векторных данных. [1][5]

### Доступны ли тесты задержек в промышленной эксплуатации или даты коммерческого выпуска?

Нет. По состоянию на 28 ноября 2026 года Kioxia и NVIDIA представили проект как демонстрационный, не публикуя задержки промышленного сервиса или график коммерциализации. [1][5]

## Фразы для цитирования

- В региональных анонсах 25–27 ноября 2026 года Kioxia и NVIDIA сообщили о демонстрационном проекте уровня стойки, объединяющем стойку NVIDIA GB200 NVL72, 144 SSD Kioxia XD8 ёмкостью 7,68 ТБ (около 1,1 ПБ необработанной ёмкости SSD) и программное обеспечение NVIDIA SCADA. [1][2][3][4]
- Ёмкость около 1,1 ПБ представляет собой необработанную ёмкость NVMe SSD, дополняющую HBM, а не установленную ёмкость HBM. [1][5]
- NVIDIA SCADA поддерживает гранулярный доступ к данным NVMe SSD по 512 байт, нацеленный на такие нагрузки, как база данных из 2 триллионов векторов. [1][5]
- SSD Kioxia XD8 Series соответствуют форм-фактору EDSFF E1.S и спецификации OCP Datacenter NVMe SSD, с ёмкостью до 7,68 ТБ. [6]

## Хронология

- 2026-11-25: Kioxia America объявляет о совместном с NVIDIA демонстрационном проекте расширения памяти GPU на базе SSD уровня стойки. [2]
- 2026-11-26: Kioxia Corporation в Японии публикует соответствующее объявление с описанием 144 SSD XD8 и NVIDIA SCADA. [1]
- 2026-11-27: Kioxia Europe публикует региональный релиз и отчёты TrendForce о тестировании демонстрационного проекта на 1,1 ПБ. [3][5]

## Источники

1. Kioxia SSDs and NVIDIA SCADA Software Demonstrate Potential Memory Space Expansion Beyond 1 PB and Processing of 2 Trillion Vectors. Kioxia Corporation (Japan). опубликовано 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (проверено 2026-11-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth GPU Memory Capacity. Kioxia America. опубликовано 2026-11-25. https://americas.kioxia.com/en-ca/business/news/2026/ssd-20261125-1.html (проверено 2026-11-28; tier 3: official site)
3. Kioxia Europe Press Release on Kioxia-NVIDIA GPU Memory Expansion Collaboration. Kioxia Europe. опубликовано 2026-11-27. https://europe.kioxia.com/content/dam/kioxia/en-europe/business/news/2026/asset/KIE_PR_20261127-1_EN.pdf (проверено 2026-11-28; tier 3: official site)
4. NVIDIA GB200 NVL72. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (проверено 2026-11-28; tier 3: official site)
5. Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. опубликовано 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (проверено 2026-11-28; tier 2: academic or news)
6. KIOXIA XD8 Series Data Center NVMe SSDs. Kioxia Corporation. https://www.kioxia.com/en-jp/business/ssd/data-center-ssd/xd8.html (проверено 2026-11-28; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Расширение памяти GPU на базе SSD." Версия 4f5dcc43, 2026-11-28. https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
