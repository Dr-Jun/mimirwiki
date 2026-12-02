---
title: "Amazon Ergo"
subtitle: "Open-Weight-Mixture-of-Experts-Sprachmodell von Amazon Frontier Model Research für Programmierung und Unternehmensagenten"
canonical_url: https://mimirwiki.com/de/wiki/amazon-ergo
language: de
page_class: entity
revision_sha256: 7b32a0ecbbcfd7ceba9dad56f434afb054c9d7fd518e6e7a1140d3abc238e27d
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/de/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/de/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/de/wiki/amazon-ergo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-ergo
  ko: https://mimirwiki.com/ko/wiki/amazon-ergo
  ja: https://mimirwiki.com/ja/wiki/amazon-ergo
  zh: https://mimirwiki.com/zh/wiki/amazon-ergo
  es: https://mimirwiki.com/es/wiki/amazon-ergo
  fr: https://mimirwiki.com/fr/wiki/amazon-ergo
  pt: https://mimirwiki.com/pt/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  it: https://mimirwiki.com/it/wiki/amazon-ergo
  hi: https://mimirwiki.com/hi/wiki/amazon-ergo
  ar: https://mimirwiki.com/ar/wiki/amazon-ergo
---

# Amazon Ergo

> Das am 1. Dezember 2026 angekündigte Amazon Ergo ist Amazons erstes intern entwickeltes Open-Weight-Modell mit 1,1 Billionen Gesamtparametern und 55 Milliarden aktiven Parametern pro Token. Es unterstützt ein Kontextfenster von 1 Million Token und bis zu 131.072 Ausgabe-Token. Die Gewichte können unter der Amazon Ergo Open-Weights License von Hugging Face heruntergeladen werden, und AWS bietet verwaltetes Hosting auf Amazon Bedrock für 1,00 US-Dollar pro Million Eingabe-Token und 3,00 US-Dollar pro Million Ausgabe-Token (Global CRIS Standard Tier) an. SGLang und Miles veröffentlichten zum Start Day-Zero-Laufzeit- und Post-Training-Unterstützung.

Amazon Ergo (Amazon Ergo-1.0) ist ein Open-Weight-Mixture-of-Experts-(MoE)-Sprachmodell, das von Amazon Frontier Model Research (FMR) für Softwareentwicklung und mehrstufige Unternehmensagenten-Workflows entwickelt wurde.

**Auch bekannt als:** Amazon Ergo-1.0, Ergo-1.0, Amazon-FMR/Ergo

## Wichtige Fakten

- **Entwickler:** Amazon Frontier Model Research (FMR) [1]
- **Veröffentlichungsdatum:** 1. Dezember 2026 [1]
- **Architektur:** MoE-Transformer (1,1 Bio. gesamt, 55 Mrd. aktiv pro Token) [2]
- **Kontext und Ausgabe:** 1 Mio. Token Kontext; 128K (131.072) max. Ausgabe [3]
- **Bedrock-Preise:** 1,00 USD Eingabe / 3,00 USD Ausgabe je 1 Mio. Token (Global CRIS) [3]

## Grunddaten

- **Modellname:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **Entwickler:** Amazon Frontier Model Research (FMR) [1]
- **Veröffentlichungsdatum:** 1. Dezember 2026 [1]
- **Modelltyp:** Open-Weight Text-zu-Text MoE-Transformer [3]
- **Gesamtparameter:** 1,1 Billionen [2]
- **Aktive Parameter:** 55 Milliarden pro Token (256 geroutete Top-8 + 1 geteilter) [2]
- **Kontextfenster:** 1.000.000 Token [3]
- **Max. Ausgabe-Token:** 131.072 Token (128K) [3]
- **Lizenz:** Amazon Ergo Open-Weights License (ab 1. Dez. 2026) [4]
- **Wissensstand:** Mai 2026 (AWS-Karte) / Juni 2026 (Hugging-Face-Karte) [3]

## Überblick über Amazon Ergo und Veröffentlichung im Dezember 2026

Amazon Ergo (auf Amazon Bedrock offiziell als Amazon Ergo-1.0 gelistet) wurde am 1. Dezember 2026 von Amazon Frontier Model Research (FMR) während der AWS re:Invent angekündigt. TechCrunch berichtete, dass Ergo Amazons erstes intern entwickeltes Open-Weight-KI-Modell ist, das für langfristige Softwareentwicklung und Unternehmensagenten-Workflows konzipiert wurde.[1][7]

Im Gegensatz zu rein proprietären Veröffentlichungen stellte Amazon die Modellgewichte auf Hugging Face im Repository Amazon-FMR/Ergo in den Genauigkeiten MXFP4, MXFP8 und BF16 bereit und startete zeitgleich die verwaltete Inferenz auf Amazon Bedrock. Am selben Tag kündigten die Teams von SGLang und Miles in Zusammenarbeit mit Amazon FMR und NVIDIA Day-Zero-Serving-Unterstützung auf NVIDIA-Vera-Rubin-, GB300-, B300- und B200-Hardware sowie Day-Zero-Unterstützung für Reinforcement-Learning-Post-Training an.[2][3][6]

## Architektur und technische Spezifikationen von Amazon Ergo

Amazon Ergo verwendet eine spärliche Mixture-of-Experts-(MoE)-Transformer-Architektur mit 1,1 Billionen Gesamtparametern, von denen 55 Milliarden für jedes Token aktiviert werden. Laut der Hugging-Face-Modellkarte und dem technischen Blog von SGLang umfasst jede Schicht 256 geroutete Experten (mit 8 aktiven pro Token) plus 1 geteilten Experten, kombiniert mit hybrider Sliding-Window- und globaler Attention.[2][6]

Amazon Ergo ist ein Text-zu-Text-Modell, das ein Eingabe-Kontextfenster von 1 Million Token und bis zu 128K (131.072) Ausgabe-Token unterstützt. Die AWS-Dokumentation nennt als Hauptanwendungsfälle die Softwareentwicklung (Funktionsimplementierung, Refactoring, Migration und DevOps-Automatisierung) sowie geschäftliche Abläufe wie Rechnungsverarbeitung und Support-Triage, mit Kompatibilität zu Coding-Harnesses wie Claude Code (über LiteLLM-Proxy), Codex, Kiro und OpenCode.[3][5]

Die Dokumentation über Amazons eigene Kanäle weist eine geringfügige Unstimmigkeit beim Wissensstand des Modells auf: Die AWS-Bedrock-Modellkarte nennt Mai 2026, während die Hugging-Face-Modellkarte für Amazon-FMR/Ergo Juni 2026 angibt. Bis zum 2. Dezember 2026 klärt keine der beiden Quellen diesen Unterschied auf.[2][3]

## Berichtete Benchmarks, Geschwindigkeit und Preise von Amazon Ergo

In seiner Ankündigung gab Amazon FMR an, dass Amazon Ergo über sieben evaluierte Coding-Benchmarks hinweg den ersten Platz unter den US-amerikanischen Open-Weight-Modellen sowie den ersten oder zweiten Platz unter allen verglichenen Open-Weight-Modellen erreichte. Bei DeepSWE (pass@1) meldete Amazon 74,2 für Ergo (Platz zwei hinter Kimi K3.1 Pro mit 77,9), und auf dem unabhängig betriebenen AutomationBench-AA-Leaderboard berichtete Amazon einen Wert von 70,0.[1]

Auf Amazon Bedrock gibt AWS an, dass Amazon Ergo-1.0 auf AWS-Trainium3-Infrastruktur mit über 400 Ausgabe-Token pro Sekunde läuft; AWS-Chips-Vice-President Ron Diamant erklärte gegenüber TechCrunch, ein Turbo-Modus erreiche über 2.000 Ausgabe-Token pro Sekunde (2.200 Ausgabe-Token pro Sekunde). Unabhängig davon meldete SGLang auf SemiAnalysis-AgentX-Coding-Agent-Traces bis zu 76.115 Token pro Sekunde pro GPU auf NVIDIA Vera Rubin und 43.874 Token pro Sekunde pro GPU auf GB300 unter Verwendung von MXFP4-Gewichten.[3][6][7]

Die On-Demand-Preise in Bedrock liegen bei 1,00 US-Dollar pro Million Eingabe-Token und 3,00 US-Dollar pro Million Ausgabe-Token im Global CRIS Standard Tier (1,10 USD Eingabe und 3,30 USD Ausgabe für US CRIS), wobei Standard, Flex und Batch zum selben Tarif angeboten werden. Diese Angaben spiegeln verwaltete Bedrock-Tarife und Benchmark-Testbedingungen wider und stellen keine verifizierten Gesamtbetriebskosten für Self-Hosting oder eine unabhängige unternehmensweite Überlegenheit dar.[3]

## Lizenzierung, Datenschutz und verantwortungsvolle KI bei Amazon Ergo

Amazon Ergo wird unter der Amazon Ergo Open-Weights License vertrieben, die am 1. Dezember 2026 in Kraft trat. Die Lizenz gewährt die kostenlose Erlaubnis zur Nutzung, Ausführung, Bereitstellung, Modifikation, Feinabstimmung, Weitergabe, Unterlizenzierung und zum Verkauf von Kopien des Modells, vorbehaltlich der Beibehaltung des Lizenzhinweises und der Einhaltung der beigefügten Exhibit A Acceptable Use Policy.[4]

Die Lizenz enthält eine kommerzielle Schwelle für Anbieter gehosteter Inferenz: Wenn ein Lizenznehmer oder seine verbundenen Unternehmen ein Model-as-a-Service-Geschäft betreiben (Bereitstellung von Drittanbieter-APIs oder gehosteten Endpunkten) mit einem aggregierten Bruttoumsatz von über 20 Millionen US-Dollar in einem beliebigen zusammenhängenden 12-Monats-Zeitraum, ist eine gesonderte schriftliche Vereinbarung mit Amazon erforderlich. Interne Nutzung, Forschung und der Einsatz von Ergo für Funktionen innerhalb der eigenen Produkte des Lizenznehmers sind von dieser Klausel ausgenommen.[4]

Laut der AWS-Bedrock-Modellkarte und der AWS Responsible AI Service Card für Amazon Ergo 1.0 arbeiten verwaltete Bedrock-Bereitstellungen mit Zero Data Retention (ZDR) und Zero Operator Access (ZOA), sodass Eingaben und Ausgaben von Kunden weder gespeichert noch für das Training verwendet werden. AWS weist darauf hin, dass nicht alle Schutzmaßnahmen der Service Card gelten, wenn Organisationen heruntergeladene Hugging-Face-Gewichte selbst hosten oder angepasste Varianten über SageMaker AI bereitstellen, wodurch die betriebliche Verantwortung auf die bereitstellende Organisation übergeht.[3][5]

## Häufig gestellte Fragen

### Ist Amazon Ergo vollständig Open Source?

Amazon Ergo ist ein Open-Weight-Modell, das unter der Amazon Ergo Open-Weights License statt unter einer OSI-anerkannten Open-Source-Lizenz veröffentlicht wurde. Es erlaubt kostenlose Nutzung, Modifikation, Weitergabe und kommerzielle Bereitstellung, verlangt jedoch die Einhaltung einer Acceptable Use Policy sowie eine gesonderte schriftliche Vereinbarung für Model-as-a-Service-Anbieter mit mehr als 20 Millionen US-Dollar jährlichem Bruttoumsatz. [4]

### Wie groß ist Amazon Ergo und welche Kontextlänge wird unterstützt?

Amazon Ergo ist ein Mixture-of-Experts-Transformer mit 1,1 Billionen Gesamtparametern und 55 Milliarden aktiven Parametern pro Token (8 von 256 gerouteten Experten plus 1 geteilter Experte pro Schicht). Es unterstützt ein Kontextfenster von 1 Million Token und bis zu 131.072 Ausgabe-Token. [2][3]

### Wie viel kostet Amazon Ergo auf Amazon Bedrock?

Auf Amazon Bedrock kostet Amazon Ergo-1.0 im Global CRIS Standard Tier 1,00 US-Dollar pro Million Eingabe-Token und 3,00 US-Dollar pro Million Ausgabe-Token bzw. im US CRIS Standard Tier 1,10 US-Dollar für Eingaben und 3,30 US-Dollar für Ausgaben. Die Kosten für Self-Hosting hängen von der eigenen Hardware und dem Serving-Stack ab. [3]

### Warum nennen Amazons Dokumente zwei verschiedene Wissensstand-Daten für Amazon Ergo?

Die AWS-Bedrock-Modellkarte nennt Mai 2026 als Wissensstand, während die Hugging-Face-Modellkarte für Amazon-FMR/Ergo Juni 2026 angibt. Bis zum 2. Dezember 2026 hat Amazon diesen Unterschied von einem Monat nicht öffentlich aufgeklärt. [2][3]

## Zitierfähige Sätze

- Amazon Frontier Model Research kündigte Amazon Ergo am 1. Dezember 2026 an und veröffentlichte offene Gewichte auf Hugging Face sowie verwaltetes Hosting auf Amazon Bedrock. [1][2][3]
- Amazon Ergo nutzt eine MoE-Architektur mit 1,1 Billionen Gesamtparametern und 55 Milliarden aktiven Parametern, einem Kontextfenster von 1 Million Token und maximal 131.072 Ausgabe-Token. [2][3][6]
- Amazon Bedrock listet Amazon Ergo-1.0 zu 1,00 USD pro Million Eingabe-Token und 3,00 USD pro Million Ausgabe-Token (Global CRIS) mit Zero Data Retention und Zero Operator Access. [3][5]
- Die Amazon Ergo Open-Weights License erlaubt kommerzielle Nutzung und Weitergabe, erfordert jedoch eine gesonderte schriftliche Vereinbarung für Model-as-a-Service-Anbieter mit über 20 Millionen USD Bruttoumsatz in 12 Monaten. [4]
- SGLang und Miles starteten am 1. Dezember 2026 Day-Zero-Serving und RL-Post-Training-Unterstützung für Amazon Ergo auf NVIDIA-Vera-Rubin- und Blackwell-GPUs. [6]
- Die AWS-Bedrock-Dokumentation nennt Mai 2026 als Wissensstand für Amazon Ergo-1.0, während die Hugging-Face-Modellkarte Juni 2026 angibt. [3][2]

## Zeitleiste

- 2026-12-01: Amazon Frontier Model Research kündigt Amazon Ergo (Ergo-1.0) an, veröffentlicht offene Gewichte auf Hugging Face, startet verwaltete Inferenz auf Amazon Bedrock und setzt die Amazon Ergo Open-Weights License in Kraft. [1][2][3][4]
- 2026-12-01: Die Teams von SGLang und Miles kündigen Day-Zero-Serving und Unterstützung für Reinforcement-Learning-Post-Training für Amazon Ergo auf NVIDIA-Vera-Rubin-, GB300-, B300- und B200-GPUs an. [6]

## Quellen

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). veröffentlicht 2026-12-01. https://www.aboutamazon.com/amazon-ergo (geprüft 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. veröffentlicht 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (geprüft 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. veröffentlicht 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (geprüft 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. veröffentlicht 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (geprüft 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. veröffentlicht 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (geprüft 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. veröffentlicht 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (geprüft 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. veröffentlicht 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (geprüft 2026-12-02; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Amazon Ergo." Version 7b32a0ec, 2026-12-02. https://mimirwiki.com/de/wiki/amazon-ergo
