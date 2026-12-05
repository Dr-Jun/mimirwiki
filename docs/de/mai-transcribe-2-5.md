---
title: "MAI-Transcribe-2.5"
subtitle: "Von Microsoft AI intern entwickeltes mehrsprachiges Modell zur Umwandlung von Sprache in Text"
canonical_url: https://mimirwiki.com/de/wiki/mai-transcribe-2-5
language: de
page_class: entity
revision_sha256: 517eee530c187b697ee75bf459eea46295eba7afeffd61d24fb6156acaec80ad
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/de/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/de/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/de/wiki/mai-transcribe-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mai-transcribe-2-5
  ko: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
  ja: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
  zh: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5
  es: https://mimirwiki.com/es/wiki/mai-transcribe-2-5
  fr: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5
  pt: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
  ru: https://mimirwiki.com/ru/wiki/mai-transcribe-2-5
  it: https://mimirwiki.com/it/wiki/mai-transcribe-2-5
  hi: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5
  ar: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5
---

# MAI-Transcribe-2.5

> MAI-Transcribe-2.5 ist ein von Microsoft AI intern entwickeltes mehrsprachiges Modell für die automatische Spracherkennung und der Nachfolger von MAI-Transcribe-2. Laut Modellkarte vom 1. Dezember 2026 unterstützt es 65 Sprachen mit automatischer Spracherkennung, Sprecherdiarisierung, Zeitstempeln auf Wortebene und bevorzugter Erkennung von bis zu 10.000 Schlüsselwörtern. Im Microsoft-Benchmark für 21 Sprachen lag die mittlere Wortfehlerrate (WER) bei 7,45 %. OpenRouter führte die API am 3. Dezember 2026 für 0,10 US-Dollar pro Stunde mit einer Angabe von 60 Sprachen.

MAI-Transcribe-2.5 ist ein mehrsprachiges Modell für die automatische Spracherkennung (Automatic Speech Recognition, ASR), das Microsoft AI intern als Nachfolger von MAI-Transcribe-2 entwickelt hat.

**Auch bekannt als:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## Wichtige Fakten

- **Entwickler:** Microsoft AI [1]
- **Datum der Modellkarte:** 1. Dezember 2026 [1]
- **Veröffentlichung auf OpenRouter:** 3. Dezember 2026 (0,10 US-Dollar pro Stunde) [2]
- **Sprachen:** 65 laut Modellkarte, 60 laut OpenRouter [1]
- **Mittlere Wortfehlerrate über 21 Sprachen:** 7,45 % gegenüber 9,50 % bei MAI-Transcribe-2 [1]
- **Höchstzahl bevorzugt erkannter Schlüsselwörter:** Bis zu 10.000 Wörter [1]

## Grunddaten

- **Kategorie:** KI-Modell für automatische Spracherkennung (ASR) [1]
- **Vorgänger:** MAI-Transcribe-2 [1]
- **Kernfunktionen:** Sprecherdiarisierung, Zeitstempel auf Wortebene, wörtliche und bereinigte Transkription [2]
- **Durchschnittlicher Rang über 21 Sprachen:** 1,05 (interner Benchmark von Microsoft) [1]
- **Geschwindigkeit bei langen Audioaufnahmen:** Bis zu 10-mal schnellere Inferenz laut Modellkarte [1]
- **Offene Modellgewichte:** Nicht veröffentlicht (API-Modell) [2]

## Überblick und Kernfunktionen

MAI-Transcribe-2.5 ist ein proprietäres Modell zur Umwandlung von Sprache in Text (Speech-to-Text, STT), das Microsoft AI intern für die Untertitelung, die Transkription von Besprechungen, Hilfsmittel für Barrierefreiheit, die Analyse von Anrufen, Arbeitsabläufe zur Inhaltsverarbeitung und sprachgesteuerte Agenten entwickelt hat.[1] Die Modellkarte vom 1. Dezember 2026 nennt gegenüber MAI-Transcribe-2 niedrigere Fehlerraten in allen getesteten Sprachen sowie eine bis zu 10-mal schnellere Inferenz bei langen Audioaufnahmen.[1]

Zu den wichtigsten Funktionen zählen die automatische Identifikation der gesprochenen Sprachen in mehrsprachigen Aufnahmen, eine verbesserte Sprecherdiarisierung (Trennung und Kennzeichnung der einzelnen Sprecher), Zeitstempel auf Wortebene, die wählbaren Transkriptionsmodi Verbatim (wörtlich) und Clean (bereinigt) sowie die bevorzugte Erkennung von bis zu 10.000 fachspezifischen Begriffen, etwa aus Produktkatalogen, Kundenlisten oder klinischen Vokabularen.[1][2]

## Benchmarks zur Genauigkeit und Einordnung der Ergebnisse

Im Genauigkeitsbenchmark von Microsoft AI für 21 Sprachen, dessen Ergebnisse in der Modellkarte stehen, erreichte MAI-Transcribe-2.5 im Mittel Rang 1,05 und eine mittlere Wortfehlerrate (Word Error Rate, WER) von 7,45 %. Die WER setzt die Zahl der ersetzten, ausgelassenen oder eingefügten Wörter ins Verhältnis zur Wortzahl des Referenztexts. Gegenüber der mittleren WER von 9,50 % bei MAI-Transcribe-2 entspricht dies rund 22 % weniger Fehlern.[1]

Unabhängige Leitfäden von Hugging Face und Artificial Analysis zur Bewertung von ASR-Systemen betonen, dass die WER und die Ergebnisse der Sprecherdiarisierung stark von den Testdatensätzen, den Audiobedingungen, der Textnormalisierung und dem Fachwortschatz abhängen.[4][5] Mit Stand vom 4. Dezember 2026 stammen die Zahlen aus Microsofts internem Benchmark direkt vom Anbieter. Unabhängige Ranglisten Dritter werden getrennt von Microsofts eigener Testreihe für 21 Sprachen geführt.[1][6]

## API-Zugang und abweichende Angaben zur Sprachanzahl

Seit dem 3. Dezember 2026 ist MAI-Transcribe 2.5 über OpenRouter unter der Modell-ID microsoft/mai-transcribe-2.5 zu einem Listenpreis von 0,10 US-Dollar pro Audiostunde verfügbar.[2][3] Entwickler können bei OpenRouter mit `verbose_json` und `timestamp_granularities` Zeitstempel für Segmente und einzelne Wörter anfordern, mit `provider.options.azure.diarization.enabled` die Sprecherdiarisierung aktivieren, über `provider.options.azure.phraseList.phrases` Phrasenlisten übergeben und über `transcribeStyle` zwischen den Ausgabeformaten Verbatim und Clean wählen.[2]

Die Plattformen machen unterschiedliche Angaben zur Sprachanzahl. Microsofts offizielle Modellkarte, aktualisiert am 1. Dezember 2026, nennt 65 unterstützte Sprachen. Auf der Modellseite von OpenRouter sind 60 Sprachen angegeben.[1][2] Details zur Modellarchitektur, zur Parameterzahl und zur Zusammensetzung der Trainingsdatensätze wurden bisher nicht veröffentlicht.[1]

## Anwendungsfälle und unveröffentlichte technische Details

Microsoft AI sieht MAI-Transcribe-2.5 für den Produktiveinsatz vor, etwa für Videountertitel, Besprechungsnotizen, Hilfsmittel für Barrierefreiheit, die Analyse von Kundendienstanrufen und Verarbeitungsketten für sprachgesteuerte Agenten in Echtzeit oder im Stapelbetrieb.[1][2] Die Unterstützung von Sprachwechseln innerhalb einer Äußerung (Code-Switching) und Phrasenlisten mit bis zu 10.000 Wörtern soll die Erkennung unternehmensspezifischer Terminologie verbessern.[1][2]

Mit Stand vom 4. Dezember 2026 hat Microsoft weder die Modellgewichte noch die Parameterzahl oder Details zum Trainingskorpus veröffentlicht. Über den bei OpenRouter angegebenen Preis von 0,10 US-Dollar pro Stunde hinaus sind keine direkten Preistarife für Azure Foundry veröffentlicht.[1][2]

## Häufig gestellte Fragen

### Wie viele Sprachen unterstützt MAI-Transcribe-2.5?

Die Modellkarte von Microsoft AI vom 1. Dezember 2026 nennt 65 Sprachen mit automatischer Identifikation der gesprochenen Sprache. OpenRouter gibt 60 Sprachen an. [1][2]

### Wie genau ist MAI-Transcribe-2.5 im Vergleich zu MAI-Transcribe-2?

Im Benchmark von Microsoft AI für 21 Sprachen erreichte MAI-Transcribe-2.5 eine mittlere Wortfehlerrate von 7,45 % gegenüber 9,50 % bei MAI-Transcribe-2. Das entspricht rund 22 % weniger Fehlern. [1]

### Was kostet die API und wie lassen sich die Sprecherdiarisierung und die bevorzugte Erkennung von Schlüsselwörtern aktivieren?

OpenRouter führt das Modell für 0,10 US-Dollar pro Stunde. Über die Parameter unter `provider.options.azure` lassen sich die Sprecherdiarisierung aktivieren und Phrasenlisten mit bis zu 10.000 Begriffen übergeben. Dort kann auch der Transkriptionsmodus Verbatim oder Clean ausgewählt werden. [2]

### Sind die Gewichte von MAI-Transcribe-2.5 oder Angaben zu seiner Architektur öffentlich verfügbar?

Nein. Mit Stand vom 4. Dezember 2026 ist MAI-Transcribe-2.5 ein proprietäres API-Modell. Microsoft AI hat die Modellgewichte, die Parameterzahl und die Zusammensetzung der Trainingsdatensätze bisher nicht offengelegt. [1][2]

## Zitierfähige Sätze

- Laut der Modellkarte von Microsoft AI vom 1. Dezember 2026 unterstützt MAI-Transcribe-2.5 65 Sprachen, Sprecherdiarisierung, Zeitstempel auf Wortebene und die bevorzugte Erkennung von bis zu 10.000 Schlüsselwörtern. [1]
- Im Microsoft-Benchmark für 21 Sprachen erreichte MAI-Transcribe-2.5 eine mittlere Wortfehlerrate von 7,45 % und einen durchschnittlichen Rang von 1,05. Gegenüber der Wortfehlerrate von 9,50 % bei MAI-Transcribe-2 entspricht dies rund 22 % weniger Fehlern. [1]
- OpenRouter führte microsoft/mai-transcribe-2.5 am 3. Dezember 2026 für 0,10 US-Dollar pro Stunde und gab 60 unterstützte Sprachen an. Microsofts Modellkarte nennt 65 Sprachen. [1][2]
- Unabhängige ASR-Leitfäden von Hugging Face und Artificial Analysis weisen darauf hin, dass die Wortfehlerrate und die Genauigkeit der Sprecherdiarisierung je nach Datensatz und Bewertungsmethode erheblich variieren. [4][5]

## Zeitleiste

- 2026-12-01: Microsoft AI aktualisiert die Modellkarte zu MAI-Transcribe-2.5 und gibt 65 unterstützte Sprachen sowie eine mittlere Wortfehlerrate von 7,45 % an. [1]
- 2026-12-03: OpenRouter führt microsoft/mai-transcribe-2.5 für 0,10 US-Dollar pro Stunde mit Azure-Anbieteroptionen. [2][3]

## Quellen

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. veröffentlicht 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (geprüft 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. veröffentlicht 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (geprüft 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. veröffentlicht 2026-12-03. https://openrouter.ai/microsoft/ (geprüft 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. veröffentlicht 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (geprüft 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. veröffentlicht 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (geprüft 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. veröffentlicht 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (geprüft 2026-12-04; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "MAI-Transcribe-2.5." Version 517eee53, 2026-12-04. https://mimirwiki.com/de/wiki/mai-transcribe-2-5
