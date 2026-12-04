---
title: "Step 5"
subtitle: "Multimodales Sprachmodell von StepFun für logisches Schlussfolgern und agentische Aufgaben mit einem Kontextfenster von 1 Million Tokens"
canonical_url: https://mimirwiki.com/de/wiki/step-5
language: de
page_class: entity
revision_sha256: 0b75116b29305b7fd119a9c3be27c9f78645ebd6615f86760609cf57910f936a
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/step-5.md
  txt: https://mimirwiki.com/de/wiki/step-5.txt
  json: https://mimirwiki.com/de/wiki/step-5.json
  jsonld: https://mimirwiki.com/de/wiki/step-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/step-5
  ko: https://mimirwiki.com/ko/wiki/step-5
  ja: https://mimirwiki.com/ja/wiki/step-5
  zh: https://mimirwiki.com/zh/wiki/step-5
  es: https://mimirwiki.com/es/wiki/step-5
  fr: https://mimirwiki.com/fr/wiki/step-5
  pt: https://mimirwiki.com/pt/wiki/step-5
  ru: https://mimirwiki.com/ru/wiki/step-5
  it: https://mimirwiki.com/it/wiki/step-5
  hi: https://mimirwiki.com/hi/wiki/step-5
  ar: https://mimirwiki.com/ar/wiki/step-5
---

# Step 5

> Step 5 ist das multimodale Reasoning-Flaggschiffmodell von StepFun für Programmierung, agentische Arbeitsabläufe und die Analyse langer Kontexte. Die API-Version `step-5` verarbeitet Text, Bilder und Videos, bietet ein Kontextfenster von 1 Million Tokens und gibt bis zu 64.000 Tokens aus. Je Million Tokens kostet die Eingabe 1,00 US-Dollar (0,10 US-Dollar bei Cache-Treffern) und die Ausgabe 2,70 US-Dollar. Bei Artificial Analysis erreichte Step 5 im Intelligence Index 40 Punkte und 112 Tokens pro Sekunde gegenüber 29 Punkten und 78 Tokens pro Sekunde bei Step 5 Preview.

Step 5 ist das multimodale Flaggschiff-Sprachmodell des chinesischen KI-Unternehmens StepFun für logisches Schlussfolgern und agentische Aufgaben. Es wurde für Softwareentwicklung, Wissensarbeit, Webdesign, wissenschaftliches Schlussfolgern und Arbeitsabläufe mit Werkzeugeinsatz entwickelt. Das Modell ist über die API von StepFun unter der Modell-ID `step-5` verfügbar. Es unterstützt ein Kontextfenster von 1 Million Tokens, bis zu 64.000 Ausgabetokens sowie Text-, Bild- und Videoeingaben. Die offiziellen Preise betragen 1,00 US-Dollar je Million Eingabetokens ohne Cache-Treffer, 0,10 US-Dollar je Million Eingabetokens mit Cache-Treffer und 2,70 US-Dollar je Million Ausgabetokens. Nach der Veröffentlichung von Step 5 Preview im September 2026 erzielte die reguläre Version von Step 5 in unabhängigen Tests von Artificial Analysis mit Stand vom 3. Dezember 2026 höhere Benchmarkwerte und eine höhere Ausgabegeschwindigkeit.

**Auch bekannt als:** step-5, StepFun Step 5, Step 5 Preview

## Wichtige Fakten

- **Entwickler:** StepFun [2]
- **Kontext und Ausgabe:** 1 Mio. Tokens Kontext / maximal 64.000 Ausgabetokens (Stand 2026-12-03) [2]
- **API-Preise (je Million Tokens):** 1,00 US-Dollar für Eingabe (0,10 bei Cache-Treffern) / 2,70 US-Dollar für Ausgabe (Stand 2026-12-03) [3]
- **Artificial Analysis:** 40 Punkte (gegenüber 29 bei Step 5 Preview) (Stand 2026-12-03) [5]

## Grunddaten

- **Entwickler:** StepFun [2]
- **Modell-ID:** step-5 [2]
- **Eingabemodalitäten:** Text, Bild, Video [2]
- **Ausgabemodalität:** Text [2]
- **Kontextfenster:** 1 Mio. Tokens (Stand 2026-12-03) [2]
- **Maximale Anzahl an Ausgabetokens:** 64.000 Tokens (Stand 2026-12-03) [2]
- **API-Preise für Eingabe / Ausgabe:** 1,00 / 2,70 US-Dollar je Million Tokens (Stand 2026-12-03) [3]
- **Architektur der Vorschauversion:** 92 Blöcke, Gated SWA + Sparse GQA [7]

## Technische Spezifikationen und Grenzen für multimodale Eingaben bei Step 5

Step 5 (`step-5`) ist das Flaggschiffmodell von StepFun für agentische Aufgaben, Softwareentwicklung, Webdesign, 3D-Szenen, interaktive Prototypen, wissenschaftliches Schlussfolgern, Cybersicherheit und KI-Forschung.[1][2] Laut der Entwicklerdokumentation von StepFun bietet Step 5 ein Kontextfenster von 1 Million Tokens und unterstützt bis zu 64.000 Ausgabetokens. Es nimmt Text, Bilder und Videos entgegen und gibt Text aus.[2]

Pro Anfrage akzeptiert Step 5 bis zu 60 Bilder per URL oder Base64 in den Formaten JPG/JPEG, PNG, WebP oder statisches GIF. Die Detailstufe lässt sich auf `low` oder `high` einstellen.[2] Für Videoeingaben akzeptiert die API Dateien in den Formaten MP4, QuickTime oder Matroska per URL, Base64 oder über `stepfile://`-Verweise der Files API. Bei Eingabe per URL ist eine einzelne MP4-Datei mit weniger als 128 MB zulässig. StepFun empfiehlt eine Videolänge von höchstens fünf Minuten.[2] Im Cookbook seiner Plattform bietet StepFun außerdem einen eigenen Leitfaden für den Einsatz der Reasoning-Funktionen von Step 5.[4]

## Die dokumentierte Architektur von Step 5 Preview

In einem technischen Blogbeitrag zu Step 5 Preview erläuterte das Team von StepFun die Architekturentscheidungen für lange agentische Abläufe mit intensivem Werkzeugeinsatz.[7] Step 5 Preview nutzte eine schmale, aber tiefe Architektur aus 92 Transformer-Blöcken, in der sich Gated Sliding Window Attention (SWA) und dünn besetzte Schichten mit voller Aufmerksamkeit (Full Attention) abwechselten. Diese Schichten verwendeten Sparse Grouped-Query Attention (Sparse GQA), um Training und Inferenz mit langen Kontexten effizient zu gestalten.[7]

StepFun beschrieb außerdem ein speziell auf Agenten zugeschnittenes System zur Datenerstellung, das sich an von Fachleuten festgelegten Grundsätzen orientiert. Hinzu kamen Verbesserungen beim bestärkenden Lernen (Reinforcement Learning), die auf Herausforderungen bei langen Aktionsfolgen (Rollouts) zielten. Dazu zählen Unterschiede zwischen Training und Inferenz, die Effizienz der Rollouts, die Kontextverwaltung und die Zuordnung von Belohnungen zu einzelnen Aktionen (Credit Assignment).[7]

## API-Preise und Abrechnung des Prompt-Cachings

Laut der offiziellen Preisdokumentation von StepFun kosten `step-5` und `step-5-preview` mit Stand vom 3. Dezember 2026 jeweils 1,00 US-Dollar je Million Eingabetokens ohne Cache-Treffer, 0,10 US-Dollar je Million Eingabetokens mit Cache-Treffer (90 % Rabatt) und 2,70 US-Dollar je Million Ausgabetokens.[3][5]

Bei `step-5` und `step-5-preview` umfasst der Eingabetarif ohne Cache-Treffer laut StepFun auch das Schreiben neuer Inhalte in den Prompt-Cache. Als Ausgabetokens werden sowohl die Tokens des Schlussfolgerungsprozesses als auch die der endgültigen Antwort abgerechnet. Bildeingaben werden ebenfalls in Tokens abgerechnet, standardmäßig mit 169 Tokens pro Bild und bei aktiviertem `detail` abhängig von der Bildgröße.[3]

## Vergleich von Step 5 und Step 5 Preview bei Artificial Analysis

Die unabhängige Benchmarkplattform Artificial Analysis bewertet die reguläre Version von Step 5 und die inzwischen als veraltet eingestufte Vorschauversion Step 5 Preview vom September 2026 auf eigenen Seiten.[5][6] Mit Stand vom 3. Dezember 2026 erreichte Step 5 im Artificial Analysis Intelligence Index 40 Punkte (gegenüber 29 bei Step 5 Preview) und eine Ausgabegeschwindigkeit von 112 Tokens pro Sekunde (gegenüber 78). Bis zum ersten Antworttoken vergingen 27,67 Sekunden (gegenüber 51,31 Sekunden). Die durchschnittliche Bearbeitungszeit betrug 7,9 Minuten pro Aufgabe (gegenüber 24,1 Minuten), die durchschnittlichen Testkosten lagen bei 1,48 US-Dollar pro Aufgabe (gegenüber 3,94 US-Dollar). Über die gesamte Testreihe hinweg gab Step 5 insgesamt 79,8 Millionen Tokens aus, gegenüber 129 Millionen bei Step 5 Preview.[5][6]

Die Verfügbarkeit über die API von StepFun und die Bereitstellung herunterladbarer Modellgewichte sind voneinander unabhängig. Artificial Analysis führt Step 5 Preview als Modell an, dessen Gewichte im September 2026 öffentlich bereitgestellt wurden. Der genaue Zeitplan für die Bereitstellung der herunterladbaren Gewichte der regulären Version von Step 5 und ihre Lizenzbedingungen blieben mit Stand vom 3. Dezember 2026 ebenso unbestätigt wie externe Langzeituntersuchungen.[2][5][6]

## Häufig gestellte Fragen

### Wie groß sind das Kontextfenster und das Ausgabelimit von Step 5 und welche Modalitäten unterstützt das Modell?

Step 5 (`step-5`) unterstützt ein Kontextfenster von 1 Million Tokens und bis zu 64.000 Ausgabetokens. Es verarbeitet Text, Bilder (bis zu 60 pro Anfrage) und Videos und gibt Text aus. [2]

### Wie viel kostet die API von Step 5?

Mit Stand vom 3. Dezember 2026 nennt StepFun für Step 5 Preise von 1,00 US-Dollar je Million Eingabetokens ohne Cache-Treffer, 0,10 US-Dollar je Million Eingabetokens mit Cache-Treffer und 2,70 US-Dollar je Million Ausgabetokens. Die Tokens des Schlussfolgerungsprozesses werden als Ausgabetokens abgerechnet. [3]

### Wie schneidet die reguläre Version von Step 5 bei Artificial Analysis im Vergleich zu Step 5 Preview ab?

Mit Stand vom 3. Dezember 2026 meldet Artificial Analysis für Step 5 einen Intelligence Index von 40 Punkten, 112 Tokens pro Sekunde und Kosten von 1,48 US-Dollar pro Aufgabe. Die inzwischen als veraltet eingestufte Version Step 5 Preview vom September 2026 erreichte 29 Punkte, 78 Tokens pro Sekunde und Kosten von 3,94 US-Dollar pro Aufgabe. [5][6]

### Steht mit dem API-Zugang auch die Veröffentlichung der herunterladbaren Modellgewichte von Step 5 fest?

Die Verfügbarkeit über die API und die öffentliche Bereitstellung der Modellgewichte sind voneinander unabhängig. Mit Stand vom 3. Dezember 2026 ist Step 5 über die API von StepFun verfügbar. Die ausgewertete Dokumentation bestätigt weder den endgültigen Zeitplan noch die Bedingungen für die öffentliche Bereitstellung der herunterladbaren Gewichte der regulären Version. [2][6]

## Zitierfähige Sätze

- Step 5 (`step-5`) ist das multimodale Reasoning-Flaggschiffmodell von StepFun. Es unterstützt ein Kontextfenster von 1 Million Tokens, bis zu 64.000 Ausgabetokens sowie Text-, Bild- und Videoeingaben. [2]
- Step 5 akzeptiert bis zu 60 Bilder pro Anfrage sowie Videos in den Formaten MP4, QuickTime oder Matroska per URL, Base64 oder über Verweise der Files API. [2]
- Mit Stand vom 3. Dezember 2026 verlangt StepFun für `step-5` 1,00 US-Dollar je Million Eingabetokens ohne Cache-Treffer, 0,10 US-Dollar je Million Eingabetokens mit Cache-Treffer und 2,70 US-Dollar je Million Ausgabetokens. [3]
- Der technische Bericht von StepFun zu Step 5 Preview beschreibt eine Architektur aus 92 Transformer-Blöcken, in der sich Gated Sliding Window Attention und dünn besetzte Schichten mit voller Aufmerksamkeit abwechseln. Letztere verwenden Sparse GQA. [7]
- Mit Stand vom 3. Dezember 2026 erreichte Step 5 bei Artificial Analysis im Intelligence Index 40 Punkte bei einer Ausgabegeschwindigkeit von 112 Tokens pro Sekunde und durchschnittlichen Kosten von 1,48 US-Dollar pro Aufgabe. [5]
- Gegenüber der inzwischen als veraltet eingestuften Version Step 5 Preview vom September 2026 (29 Punkte im Intelligence Index, 78 Tokens pro Sekunde, 24,1 Minuten pro Aufgabe) sank bei Step 5 die durchschnittliche Bearbeitungszeit auf 7,9 Minuten und die Menge der ausgegebenen Tokens von 129 Millionen auf 79,8 Millionen. [5][6]

## Zeitleiste

- 2026-09: StepFun veröffentlicht Step 5 Preview mit einer Architektur aus 92 Blöcken, die Gated Sliding Window Attention und Sparse GQA kombiniert. [6][7]
- 2026-12: StepFun veröffentlicht die reguläre Version von Step 5 (`step-5`) auf seiner Plattform. Sie bietet ein multimodales Kontextfenster von 1 Million Tokens und geht mit aktualisierten Benchmarkwerten von Artificial Analysis einher. [1][2][5]

## Quellen

1. Step 5 - StepFun. StepFun. https://www.stepfun.com/step-5/ (geprüft 2026-12-03; tier 3: official site)
2. Step 5 - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/models/step-5 (geprüft 2026-12-03; tier 3: official site)
3. Pricing and Rate Limits - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/pricing/details (geprüft 2026-12-03; tier 3: official site)
4. Step 5 Reasoning - StepFun Open Platform Cookbook. StepFun. https://platform.stepfun.ai/cookbook/step-5-reasoning (geprüft 2026-12-03; tier 3: official site)
5. Step 5 - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5 (geprüft 2026-12-03; tier 2: academic or news)
6. Step 5 Preview - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5-preview (geprüft 2026-12-03; tier 2: academic or news)
7. Step 5 Preview: Architecture and Training for Agentic Work. StepFun Team. https://platform.stepfun.ai/blog/inside-step-5-preview (geprüft 2026-12-03; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Step 5." Version 0b75116b, 2026-12-03. https://mimirwiki.com/de/wiki/step-5
