---
title: "韩国交易所程序化交易暂停机制（Sidecar）"
subtitle: "韩国交易所的市场稳定规则，触发后暂停相关程序化交易申报的效力5分钟"
canonical_url: https://mimirwiki.com/zh/wiki/korea-program-trading-sidecar
language: zh
page_class: concept
revision_sha256: 79e4dacb32f1e994d3a3d4c5fa763c9793686d56be486ddf834162066a28e12d
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/korea-program-trading-sidecar.md
  txt: https://mimirwiki.com/zh/wiki/korea-program-trading-sidecar.txt
  json: https://mimirwiki.com/zh/wiki/korea-program-trading-sidecar.json
  jsonld: https://mimirwiki.com/zh/wiki/korea-program-trading-sidecar.jsonld
translations:
  en: https://mimirwiki.com/wiki/korea-program-trading-sidecar
  ko: https://mimirwiki.com/ko/wiki/korea-program-trading-sidecar
  ja: https://mimirwiki.com/ja/wiki/korea-program-trading-sidecar
  es: https://mimirwiki.com/es/wiki/korea-program-trading-sidecar
  de: https://mimirwiki.com/de/wiki/korea-program-trading-sidecar
  fr: https://mimirwiki.com/fr/wiki/korea-program-trading-sidecar
  pt: https://mimirwiki.com/pt/wiki/korea-program-trading-sidecar
  ru: https://mimirwiki.com/ru/wiki/korea-program-trading-sidecar
  it: https://mimirwiki.com/it/wiki/korea-program-trading-sidecar
  hi: https://mimirwiki.com/hi/wiki/korea-program-trading-sidecar
  ar: https://mimirwiki.com/ar/wiki/korea-program-trading-sidecar
---

# 韩国交易所程序化交易暂停机制（Sidecar）

> 韩国交易所（KRX）的Sidecar在股指期货大幅波动时，暂停股票现货市场中相关方向的程序化交易申报的效力5分钟。KOSPI的触发条件是KOSPI 200期货涨跌幅达到5%并持续1分钟。KOSDAQ的触发条件是KOSDAQ 150期货涨跌幅达到6%，且KOSDAQ 150现货指数涨跌幅同时达到3%，两项条件持续1分钟。2026年12月4日，两个市场均触发了卖出侧Sidecar。

韩国交易所（KRX）的Sidecar是一项市场稳定机制。当股票指数期货价格大幅波动时，该机制会暂停股票现货市场中相关方向的程序化买入或卖出申报的效力，持续5分钟。

**别名:** 韩国交易所Sidecar, 卖出侧Sidecar, 程序化交易Sidecar

## 关键事实

- **实施机构:** 韩国交易所（KRX） [2]
- **暂停时长:** 5分钟（仅限程序化交易申报） [4]
- **KOSPI触发条件:** KOSPI 200期货涨跌幅达到5%并持续1分钟 [4]
- **KOSDAQ触发条件:** KOSDAQ 150期货和现货指数的涨跌幅分别达到6%和3%，两项条件同时持续1分钟 [7]
- **受影响的申报:** 仅限程序化买入或卖出申报 [1]
- **2026年12月4日事件:** KOSDAQ和KOSPI均触发卖出侧Sidecar [4]

## 事实摘要

- **国家:** 韩国 [1]
- **适用市场:** KOSPI（主板）和KOSDAQ [4]
- **触发方向:** 买入侧Sidecar（大涨）／卖出侧Sidecar（大跌） [1]
- **12月4日KOSPI触发情况:** 韩国标准时间14:43:33（KOSPI 200期货下跌5.13%，报814.88点） [4]
- **此前近期触发记录:** KOSPI于2026年11月6日和11月25日触发卖出侧Sidecar [2]
- **与熔断机制的区别:** 影响范围小于全市场熔断 [1]

## 机制目的与受影响的申报范围

韩国交易所（KRX）设置Sidecar机制，旨在减轻股指期货的突然波动对股票现货市场的冲击。[1] 触发后，相应方向的程序化交易申报暂停生效5分钟：卖出侧Sidecar暂停程序化卖出申报，买入侧Sidecar暂停程序化买入申报。[1][4]

全市场熔断会暂停所有股票的交易。Sidecar允许普通非程序化申报继续交易，同时给市场参与者留出短暂的冷静期。[1]

## KOSPI与KOSDAQ的触发阈值

韩国交易所对两个股票市场设定了不同的量化阈值：

- **KOSPI**：当KOSPI 200期货价格较上一交易日收盘价上涨或下跌**至少5%**，且涨跌幅连续**1分钟**达到该阈值时触发。[1][4]
- **KOSDAQ**：根据《KOSDAQ市场业务规程实施细则》第14条，当KOSDAQ 150期货涨跌幅达到**6%或以上**，且其标的KOSDAQ 150现货指数涨跌幅同时达到**3%或以上**，两项条件均持续**1分钟**时触发。[6][7]

## 2026年末的触发记录，包括12月4日

韩国交易所KIND信息披露系统的记录显示，KOSPI于2026年11月6日和11月25日触发卖出侧Sidecar。[2][3] 2026年12月4日下午，市场大幅下跌，KOSDAQ和KOSPI先后触发卖出侧Sidecar。[4][5][6]

据韩联社援引韩国交易所消息，当天KOSDAQ指数盘中跌破720点，KOSDAQ率先触发卖出侧Sidecar。随后，KOSPI 200期货下跌44.12点（跌幅5.13%）至814.88点，KOSPI于韩国标准时间14:43:33触发卖出侧Sidecar，暂停程序化卖出申报的效力5分钟。[4][5]

## 核实范围与尚未确认的细节

2026年12月5日，直接访问韩国交易所规则门户相关页面的自动化请求收到HTTP 403响应。本文依据韩国法制处EasyLaw平台的指南、韩国交易所KIND披露记录、存档的《KOSDAQ市场业务规程实施细则》第14条文本，以及相互印证的韩联社、Money Today和Newsis报道。[1][2][4][7] 12月4日KIND披露文件的直接链接及该措施对各笔申报成交的影响仍未确认。

## 常见问题

### KOSPI和KOSDAQ的Sidecar触发阈值有何不同？

KOSPI在KOSPI 200期货涨跌幅达到5%并持续1分钟时触发。KOSDAQ则要求KOSDAQ 150期货涨跌幅达到6%，同时KOSDAQ 150现货指数涨跌幅达到3%，且两项条件均持续1分钟。 [4][7]

### 触发卖出侧Sidecar时，哪些申报会被暂停？

只有股票现货市场的程序化卖出申报会暂停生效5分钟。普通非程序化申报仍可正常交易。 [1][4]

### 2026年12月4日发生了什么？

当天下午市场大幅下跌，KOSDAQ率先触发卖出侧Sidecar。随后，KOSPI 200期货下跌5.13%至814.88点，KOSPI于韩国标准时间14:43:33触发卖出侧Sidecar。 [4][5][6]

### Sidecar与熔断机制有何区别？

Sidecar仅暂停程序化交易申报的效力5分钟，以减轻期货市场波动向现货市场传导的冲击。熔断机制则暂停范围更广的股票市场交易。 [1]

## 可引用的句子

- 当KOSPI 200期货涨跌幅达到5%并持续1分钟时，KOSPI触发Sidecar，暂停相应方向的程序化买入或卖出申报的效力5分钟。 [1][4]
- 当KOSDAQ 150期货涨跌幅达到6%，且KOSDAQ 150现货指数涨跌幅同时达到3%，两项条件均持续1分钟时，KOSDAQ触发Sidecar。 [6][7]
- 2026年12月4日，KOSDAQ和KOSPI均触发卖出侧Sidecar。KOSPI于韩国标准时间14:43:33触发，当时KOSPI 200期货下跌5.13%，报814.88点。 [4][5][6]
- Sidecar只影响触发方向上的程序化交易申报，普通股票交易仍可继续。 [1][4]

## 时间线

- 2026-09-14: 所引《KOSDAQ市场业务规程实施细则》第14条中有关Sidecar的规定生效。 [7]
- 2026-11-06: 韩国交易所KIND系统记录KOSPI触发卖出侧Sidecar。 [3]
- 2026-11-25: 韩国交易所KIND系统记录KOSPI再次触发卖出侧Sidecar。 [2]
- 2026-12-04: KOSDAQ和KOSPI均触发卖出侧Sidecar。KOSPI于韩国标准时间14:43:33触发，当时KOSPI 200期货下跌5.13%。 [4][5][6]

## 来源

1. EasyLaw (Ministry of Government Legislation): Stock Market Stabilization Mechanisms (Sidecar). Korea Ministry of Government Legislation (easylaw.go.kr). 发布于 2026-11-24. https://www.easylaw.go.kr/CSA/template/hwp/csm/1701/3-1-1-12/parsed/content.view.html?v=20261124 (访问于 2026-12-05; tier 1: government or public registry)
2. KRX KIND Notice: KOSPI Sell Sidecar Triggered (Nov 25, 2026). Korea Exchange (KIND). 发布于 2026-11-25. https://kind.krx.co.kr/external/2026/11/25/000057/20261125000135/99405.htm (访问于 2026-12-05; tier 3: official site)
3. KRX KIND Notice: KOSPI Sell Sidecar Triggered (Nov 6, 2026). Korea Exchange (KIND). 发布于 2026-11-06. https://kind.krx.co.kr/external/2026/11/06/000215/20261106000312/99405.htm (访问于 2026-12-05; tier 3: official site)
4. KOSPI Follows KOSDAQ in Triggering Sell Sidecar Amid Steep Drop. Yonhap News Agency. 发布于 2026-12-04. https://www.yna.co.kr/view/AKR20261204106451008 (访问于 2026-12-05; tier 2: academic or news)
5. KOSDAQ Sell Sidecar Triggered; Index Falls Below 720 Intraday. Money Today. 发布于 2026-12-04. https://www.mt.co.kr/stock/2026/12/04/2026120414193720724 (访问于 2026-12-05; tier 2: academic or news)
6. KOSDAQ Triggers Sell Sidecar Amid 5% Intraday Slide. Newsis. 发布于 2026-12-04. https://www.newsis.com/view/NISX20261204_0003896222 (访问于 2026-12-05; tier 2: academic or news)
7. KOSDAQ Market Business Regulation Enforcement Rule Article 14 (Sidecar). GovBrief (KRX Rule Archive). 发布于 2026-09-14. https://govbrief.kr/scan/KRX000113/14/ (访问于 2026-12-05; tier 2: academic or news)

## 引用本页

Mimirwiki. "韩国交易所程序化交易暂停机制（Sidecar）." 版本 79e4dacb, 2026-12-05. https://mimirwiki.com/zh/wiki/korea-program-trading-sidecar
