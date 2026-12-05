---
title: "Korea Exchange Program-Trading Sidecar"
subtitle: "KRX market-stabilization rule that pauses program-trading order effectiveness for five minutes"
canonical_url: https://mimirwiki.com/wiki/korea-program-trading-sidecar
language: en
page_class: concept
revision_sha256: 5da56c398887aac1d7bf0e52f2840b5d1786b95beaea05657bb3405cf6a2899c
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/korea-program-trading-sidecar.md
  txt: https://mimirwiki.com/wiki/korea-program-trading-sidecar.txt
  json: https://mimirwiki.com/wiki/korea-program-trading-sidecar.json
  jsonld: https://mimirwiki.com/wiki/korea-program-trading-sidecar.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/korea-program-trading-sidecar
  ja: https://mimirwiki.com/ja/wiki/korea-program-trading-sidecar
  zh: https://mimirwiki.com/zh/wiki/korea-program-trading-sidecar
  es: https://mimirwiki.com/es/wiki/korea-program-trading-sidecar
  de: https://mimirwiki.com/de/wiki/korea-program-trading-sidecar
  fr: https://mimirwiki.com/fr/wiki/korea-program-trading-sidecar
  pt: https://mimirwiki.com/pt/wiki/korea-program-trading-sidecar
  ru: https://mimirwiki.com/ru/wiki/korea-program-trading-sidecar
  it: https://mimirwiki.com/it/wiki/korea-program-trading-sidecar
  hi: https://mimirwiki.com/hi/wiki/korea-program-trading-sidecar
  ar: https://mimirwiki.com/ar/wiki/korea-program-trading-sidecar
---

# Korea Exchange Program-Trading Sidecar

> The Korea Exchange (KRX) sidecar temporarily suspends the effectiveness of program-trading buy or sell quotes in the cash equity market for five minutes when index futures move sharply. On KOSPI, a sidecar triggers when KOSPI 200 futures rise or fall at least 5% for one minute; on KOSDAQ, it triggers when KOSDAQ 150 futures move at least 6% and the KOSDAQ 150 spot index moves at least 3% simultaneously for one minute. On December 4, 2026, sell sidecars were triggered on both KOSDAQ and KOSPI.

The Korea Exchange (KRX) sidecar is a market-stabilization mechanism that temporarily suspends the effectiveness of program-trading buy or sell quotes in the spot equity market for five minutes when equity index futures move sharply.

**Also known as:** KRX Sidecar, Sell Sidecar, Program-Trading Sidecar

## Key facts

- **Operator:** Korea Exchange (KRX) [2]
- **Suspension Duration:** 5 minutes (program-trading quotes only) [4]
- **KOSPI Trigger:** KOSPI 200 futures +/-5% for 1 minute [4]
- **KOSDAQ Trigger:** KOSDAQ 150 futures +/-6% & spot +/-3% for 1 min [7]
- **Affected Orders:** Program buy or sell quotes (not all trading) [1]
- **Dec 4, 2026 Event:** Sell sidecars triggered on both KOSDAQ and KOSPI [4]

## Basic facts

- **Country:** South Korea [1]
- **Markets Covered:** KOSPI (Main Board) and KOSDAQ [4]
- **Trigger Direction:** Buy sidecar (surge) / Sell sidecar (drop) [1]
- **KOSPI Dec 4 Trigger:** 14:43:33 KST (KOSPI 200 futures -5.13%, 814.88) [4]
- **Recent Prior Triggers:** KOSPI sell sidecars on Nov 6 and Nov 25, 2026 [2]
- **Distinction:** Narrower than market-wide circuit breakers [1]

## Purpose and Scope of Affected Orders

The Korea Exchange (KRX) sidecar is designed to buffer the cash stock market from sudden volatility spilling over from index futures.[1] When triggered, it suspends the effectiveness of program-trading quotes in the corresponding direction (program sell quotes during a sell sidecar, or program buy quotes during a buy sidecar) for five minutes.[1][4]

Unlike a market-wide circuit breaker, which halts trading across all stocks, the sidecar leaves regular non-program orders open while giving market participants a brief cooling-off window.[1]

## KOSPI vs. KOSDAQ Activation Thresholds

KRX applies different quantitative thresholds to its two equity markets:

- **KOSPI**: Triggered when the KOSPI 200 futures price rises or falls by **5% or more** from the previous trading day's closing price and remains at that level for **one minute**.[1][4]
- **KOSDAQ**: Under KOSDAQ Market Business Regulation Enforcement Rule Article 14, triggered when KOSDAQ 150 futures move by **6% or more** and the underlying KOSDAQ 150 spot index simultaneously moves by **3% or more** for **one minute**.[6][7]

## Late-2026 Activations Including December 4, 2026

KRX KIND disclosure records show KOSPI sell sidecars were triggered on November 6 and November 25, 2026.[2][3] On the afternoon of December 4, 2026, steep market declines triggered sell sidecars sequentially on both KOSDAQ and KOSPI.[4][5][6]

According to Yonhap News Agency citing KRX, the KOSPI sell sidecar activated at 14:43:33 KST when KOSPI 200 futures dropped 44.12 points (-5.13%) to 814.88, pausing program sell quote effectiveness for five minutes, following an earlier KOSDAQ sell sidecar as the KOSDAQ index slid intraday below the 720 level.[4][5]

## Verification Scope and Unconfirmed Details

Direct KRX regulation portal pages returned HTTP 403 to automated requests on December 5, 2026; this article relies on Ministry of Government Legislation EasyLaw guidance, KRX KIND disclosures, archived KOSDAQ Rule Article 14 text, and corroborated Yonhap, Money Today, and Newsis reports.[1][2][4][7] Direct December 4 KIND filing URLs and order-by-order execution impacts remain unconfirmed.

## Frequently asked questions

### How do KOSPI and KOSDAQ sidecar trigger thresholds differ?

KOSPI triggers when KOSPI 200 futures move 5% or more for one minute, whereas KOSDAQ requires KOSDAQ 150 futures to move 6% or more and the KOSDAQ 150 spot index to move 3% or more simultaneously for one minute. [4][7]

### Which orders are paused when a sell sidecar triggers?

Only program-trading sell quotes in the cash equity market have their effectiveness suspended for five minutes; regular non-program orders continue trading. [1][4]

### What happened on December 4, 2026?

Steep afternoon declines triggered sell sidecars on KOSDAQ first and then on KOSPI at 14:43:33 KST when KOSPI 200 futures fell 5.13% to 814.88. [4][5][6]

### How is a sidecar different from a circuit breaker?

A sidecar only pauses program-trading quotes for five minutes to curb futures-driven spillover, whereas a circuit breaker halts trading across the broader stock market. [1]

## Quotable sentences

- A KOSPI sidecar activates when KOSPI 200 futures move at least 5% for one minute, suspending program buy or sell quote effectiveness for five minutes. [1][4]
- A KOSDAQ sidecar activates when KOSDAQ 150 futures move at least 6% and the KOSDAQ 150 spot index moves at least 3% simultaneously for one minute. [6][7]
- On December 4, 2026, sell sidecars were triggered on both KOSDAQ and KOSPI (KOSPI at 14:43:33 KST with KOSPI 200 futures down 5.13% at 814.88). [4][5][6]
- The sidecar applies only to program-trading quotes in the triggered direction rather than halting all regular stock trading. [1][4]

## Timeline

- 2026-09-14: Effective date of the referenced KOSDAQ Market Business Regulation Enforcement Rule Article 14 on sidecars. [7]
- 2026-11-06: KRX KIND records a KOSPI sell sidecar activation. [3]
- 2026-11-25: KRX KIND records another KOSPI sell sidecar activation. [2]
- 2026-12-04: Sell sidecars trigger on both KOSDAQ and KOSPI (KOSPI at 14:43:33 KST as KOSPI 200 futures drop 5.13%). [4][5][6]

## Sources

1. EasyLaw (Ministry of Government Legislation): Stock Market Stabilization Mechanisms (Sidecar). Korea Ministry of Government Legislation (easylaw.go.kr). published 2026-11-24. https://www.easylaw.go.kr/CSA/template/hwp/csm/1701/3-1-1-12/parsed/content.view.html?v=20261124 (checked 2026-12-05; tier 1: government or public registry)
2. KRX KIND Notice: KOSPI Sell Sidecar Triggered (Nov 25, 2026). Korea Exchange (KIND). published 2026-11-25. https://kind.krx.co.kr/external/2026/11/25/000057/20261125000135/99405.htm (checked 2026-12-05; tier 3: official site)
3. KRX KIND Notice: KOSPI Sell Sidecar Triggered (Nov 6, 2026). Korea Exchange (KIND). published 2026-11-06. https://kind.krx.co.kr/external/2026/11/06/000215/20261106000312/99405.htm (checked 2026-12-05; tier 3: official site)
4. KOSPI Follows KOSDAQ in Triggering Sell Sidecar Amid Steep Drop. Yonhap News Agency. published 2026-12-04. https://www.yna.co.kr/view/AKR20261204106451008 (checked 2026-12-05; tier 2: academic or news)
5. KOSDAQ Sell Sidecar Triggered; Index Falls Below 720 Intraday. Money Today. published 2026-12-04. https://www.mt.co.kr/stock/2026/12/04/2026120414193720724 (checked 2026-12-05; tier 2: academic or news)
6. KOSDAQ Triggers Sell Sidecar Amid 5% Intraday Slide. Newsis. published 2026-12-04. https://www.newsis.com/view/NISX20261204_0003896222 (checked 2026-12-05; tier 2: academic or news)
7. KOSDAQ Market Business Regulation Enforcement Rule Article 14 (Sidecar). GovBrief (KRX Rule Archive). published 2026-09-14. https://govbrief.kr/scan/KRX000113/14/ (checked 2026-12-05; tier 2: academic or news)

## Cite this page

Mimirwiki. "Korea Exchange Program-Trading Sidecar." Version 5da56c39, 2026-12-05. https://mimirwiki.com/wiki/korea-program-trading-sidecar
