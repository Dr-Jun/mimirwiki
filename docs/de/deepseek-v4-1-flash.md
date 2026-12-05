---
title: "DeepSeek-V4.1-Flash"
subtitle: "Multimodales Mixture-of-Experts-Modell von DeepSeek mit offenen Gewichten, 552 Milliarden Basisparametern und 196 Milliarden Engram-Parametern"
canonical_url: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
language: de
page_class: entity
revision_sha256: ae3377a873f2e28c4059651627b4e6651f0fc827cebdd229e290a38eb25e0114
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

# DeepSeek-V4.1-Flash

> DeepSeek veröffentlichte das multimodale Mixture-of-Experts-Modell (MoE) DeepSeek-V4.1-Flash am 10. September 2026 mit offenen Gewichten unter der MIT-Lizenz. Der technische Bericht folgte am 17. September (arXiv:2609.19969), das Update 1017 am 17. Oktober 2026 (API-Modellname: deepseek-flash). Die asymmetrische kausale Encoder-Decoder-Architektur kombiniert 552 Milliarden Basisparameter (8 Milliarden für die Eingabe und 16 Milliarden für die Ausgabe aktiv) mit 196 Milliarden Engram-Parametern. Insgesamt hat das Modell 748 Milliarden Parameter und ein Kontextfenster von einer Million Tokens. Am 3. Dezember 2026 demonstrierte Axel Labs den Betrieb mit den Gewichten des Updates 1017 auf einer einzelnen RTX 4090 mit 24 GB Grafikspeicher und 468,1 GiB Server-Arbeitsspeicher.

DeepSeek-V4.1-Flash ist ein multimodales Mixture-of-Experts-Modell (MoE), dessen Gewichte DeepSeek am 10. September 2026 unter der MIT-Lizenz veröffentlichte.

**Auch bekannt als:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Wichtige Fakten

- **Entwickler:** DeepSeek [1]
- **Erstveröffentlichung:** 10. September 2026 (Update 1017: 17. Oktober 2026) [1]
- **Architektur:** Asymmetrisches kausales Encoder-Decoder-MoE mit Engram [1]
- **Parameterzahl:** 552 Milliarden Basisparameter und 196 Milliarden Engram-Parameter (insgesamt 748 Milliarden) [2]
- **Aktive Parameter:** 8 Milliarden für die Eingabe, 16 Milliarden für die Ausgabe [1]
- **Lizenz / Kontext:** MIT-Lizenz / bis zu 1 Million Tokens [3]

## Grunddaten

- **Kategorie:** Multimodales MoE-Sprachmodell [1]
- **Lizenz:** MIT (offene Gewichte) [3]
- **Technischer Bericht:** arXiv:2609.19969 (17. September 2026) [2]
- **API-Modellname:** deepseek-flash [5]
- **Aktualisierter Checkpoint:** DeepSeek-V4.1-Flash-1017 (17. Oktober 2026) [4]
- **Demonstration im Dezember 2026:** Axel Labs: eine RTX 4090 und 468,1 GiB Host-Arbeitsspeicher [7]

## Asymmetrische MoE-Architektur und Aufteilung der Parameter

DeepSeek stellte DeepSeek-V4.1-Flash am 10. September 2026 als kleinstes Modell seiner neuen multimodalen Architekturfamilie mit nativem Bildverständnis vor. Den zugehörigen technischen Bericht veröffentlichte das Unternehmen am 17. September 2026 (arXiv:2609.19969).[1][2]

Das Modell verwendet eine asymmetrische kausale Encoder-Decoder-Architektur nach dem Mixture-of-Experts-Prinzip (MoE). Sie aktiviert 8 Milliarden Parameter für die Verarbeitung der Eingabe und 16 Milliarden für die Erzeugung der Ausgabe und senkt zugleich den Speicherbedarf des KV-Caches.[1] Der technische Bericht unterscheidet **552 Milliarden Parameter des Basisnetzes** und **196 Milliarden Engram-Parameter** (insgesamt 748 Milliarden). Das Kontextfenster umfasst maximal eine Million Tokens.[2]

## Offene Gewichte, Update 1017 und API-Zugang

DeepSeek veröffentlichte die ursprünglichen Gewichte von DeepSeek-V4.1-Flash auf Hugging Face unter der MIT-Lizenz.[3] Am 17. Oktober 2026 veröffentlichte das Unternehmen den aktualisierten Checkpoint `DeepSeek-V4.1-Flash-1017` zusammen mit einer API-Dokumentation, die `deepseek-flash` als Modellnamen für die von DeepSeek betriebene API nennt.[4][5][6] Das Modell kann mit den offenen Gewichten selbst betrieben oder über die von DeepSeek gehostete API genutzt werden.[4][5]

## Server-Demonstration mit einer einzelnen RTX 4090 am 3. Dezember 2026

DeepSeek-V4.1-Flash geriet Anfang Dezember 2026 erneut in die Schlagzeilen der Branche, nachdem Axel Labs am 3. Dezember eine Demonstration veröffentlicht hatte. Das Unternehmen führte `deepseek-ai/DeepSeek-V4.1-Flash-1017` mit insgesamt 748 Milliarden Parametern auf einer einzelnen NVIDIA GeForce RTX 4090 mit 24 GB Grafikspeicher und einem AMD EPYC 9534 als Serverprozessor aus. Die Gewichte lagen in der ursprünglich veröffentlichten Genauigkeit FP8 + MXFP4 vor und wurden ohne erneute Quantisierung verwendet.[7]

Axel Labs meldete beim Betrieb mit seiner Axel Engine eine residente Belegung des Host-Arbeitsspeichers von 468,1 GiB. In einem protokollierten Lauf zu einer einzelnen Chat-Anfrage ohne aktivierten Denkmodus erzeugte das Modell 6.862 Ausgabetokens in 91,61 Sekunden. Die Rate beim Decodieren lag bei 78,76 Tokens pro Sekunde. Über die gesamte Laufzeit einschließlich der 4,50 Sekunden bis zum ersten Token lag sie bei 74,91 Tokens pro Sekunde.[7]

## Geltungsbereich der Messung und unbestätigte Angaben

Der von Axel Labs gemeldete Durchsatz gilt für den eingesetzten Serverprozessor, die Belegung von 468,1 GiB Host-Arbeitsspeicher und den Betrieb mit der konkreten Einzelanfrage.[7] Mit Stand vom 5. Dezember 2026 waren weder eine unabhängige Reproduktion durch Dritte noch ein vergleichbarer Durchsatz auf handelsüblichen Desktop-PCs bestätigt.

## Häufig gestellte Fragen

### Warum werden für DeepSeek-V4.1-Flash sowohl 552 als auch 748 Milliarden Parameter angegeben?

Der technische Bericht von DeepSeek unterscheidet 552 Milliarden MoE-Basisparameter (8 Milliarden für die Eingabe und 16 Milliarden für die Ausgabe aktiv) und 196 Milliarden Engram-Parameter. Zusammen ergeben beide Komponenten 748 Milliarden Parameter. [1][2][7]

### Ist DeepSeek-V4.1-Flash Open Source, und wie lässt es sich über die API nutzen?

DeepSeek veröffentlichte den ursprünglichen Checkpoint und den Checkpoint 1017 auf Hugging Face unter der MIT-Lizenz. Für den Zugriff über die von DeepSeek gehostete API lautet der Modellname deepseek-flash. [3][4][5]

### Zeigt die Demonstration von Axel Labs im Dezember 2026, dass DeepSeek-V4.1-Flash auf einem handelsüblichen Gaming-PC läuft?

Die Demonstration verwendete eine einzelne RTX 4090 mit 24 GB Grafikspeicher und erforderte einen AMD EPYC 9534 als Serverprozessor sowie 468,1 GiB resident belegten Host-Arbeitsspeicher. Das liegt weit über der üblichen Arbeitsspeicherausstattung eines handelsüblichen PCs. [7]

### Was änderte sich mit DeepSeek-V4.1-Flash-1017?

DeepSeek-V4.1-Flash-1017 ist ein aktualisierter Checkpoint, den DeepSeek am 17. Oktober 2026 auf Hugging Face zusammen mit aktualisierten Versionshinweisen zur API veröffentlichte. [4][5][6]

## Zitierfähige Sätze

- DeepSeek veröffentlichte DeepSeek-V4.1-Flash am 10. September 2026 unter der MIT-Lizenz. Das Modell bietet natives Bildverständnis und verwendet eine asymmetrische kausale Encoder-Decoder-MoE-Architektur. [1][3]
- Der technische Bericht arXiv:2609.19969 unterscheidet 552 Milliarden Basisparameter (8 Milliarden für die Eingabe und 16 Milliarden für die Ausgabe aktiv) und 196 Milliarden Engram-Parameter. Das Modell hat insgesamt 748 Milliarden Parameter und ein Kontextfenster von einer Million Tokens. [1][2]
- DeepSeek veröffentlichte den aktualisierten Checkpoint DeepSeek-V4.1-Flash-1017 am 17. Oktober 2026 und führt das Modell in seiner gehosteten API unter dem Namen deepseek-flash. [4][5][6]
- Am 3. Dezember 2026 demonstrierte Axel Labs den Betrieb mit den Gewichten aller 748 Milliarden Parameter in FP8 + MXFP4 auf einer einzelnen RTX 4090 mit 24 GB Grafikspeicher und einem AMD EPYC 9534. Dabei waren 468,1 GiB Host-Arbeitsspeicher resident belegt. [7]

## Zeitleiste

- 2026-09-10: DeepSeek kündigt DeepSeek-V4.1-Flash an, ein multimodales MoE-Modell mit Gewichten unter der MIT-Lizenz. [1][3]
- 2026-09-17: DeepSeek reicht den technischen Bericht arXiv:2609.19969 ein, der 552 Milliarden Basisparameter, 196 Milliarden Engram-Parameter und ein Kontextfenster von einer Million Tokens beschreibt. [2]
- 2026-10-17: DeepSeek veröffentlicht den Checkpoint DeepSeek-V4.1-Flash-1017 und aktualisiert die API-Dokumentation für deepseek-flash. [4][5][6]
- 2026-12-03: Axel Labs demonstriert den Betrieb von DeepSeek-V4.1-Flash-1017 mit 748 Milliarden Parametern auf einer einzelnen RTX 4090 mit 24 GB Grafikspeicher und einem AMD EPYC 9534. Dabei nutzt das System 468,1 GiB Host-Arbeitsspeicher. [7]

## Quellen

1. Introducing DeepSeek-V4.1-Flash: Smarter, Faster, More Efficient. DeepSeek. veröffentlicht 2026-09-10. https://deepseek.com/en/news/deepseek-v4-1-flash/ (geprüft 2026-12-05; tier 3: official site)
2. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. veröffentlicht 2026-09-17. https://arxiv.org/html/2609.19969 (geprüft 2026-12-05; tier 2: academic or news)
3. deepseek-ai/DeepSeek-V4.1-Flash Model Card. Hugging Face. veröffentlicht 2026-09-10. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash (geprüft 2026-12-05; tier 2: academic or news)
4. deepseek-ai/DeepSeek-V4.1-Flash-1017 Model Card. Hugging Face. veröffentlicht 2026-10-17. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 (geprüft 2026-12-05; tier 2: academic or news)
5. DeepSeek-V4.1-Flash-1017 Release Announcement. DeepSeek API Docs. veröffentlicht 2026-10-17. https://api-docs.deepseek.com/news/news261017/ (geprüft 2026-12-05; tier 3: official site)
6. DeepSeek API Updates and Release History. DeepSeek API Docs. veröffentlicht 2026-10-17. https://api-docs.deepseek.com/updates/ (geprüft 2026-12-05; tier 3: official site)
7. Running DeepSeek-V4.1-Flash on One RTX 4090. Axel Labs. veröffentlicht 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (geprüft 2026-12-05; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "DeepSeek-V4.1-Flash." Version ae3377a8, 2026-12-05. https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
