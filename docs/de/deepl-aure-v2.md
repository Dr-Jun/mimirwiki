---
title: "DeepL Aure v2"
subtitle: "Durchgängiges Echtzeitmodell für die direkte Übersetzung gesprochener Sprache in DeepL Voice mit sechs Sprachen zum Start"
canonical_url: https://mimirwiki.com/de/wiki/deepl-aure-v2
language: de
page_class: entity
revision_sha256: 86f6e485cf2201c42c30a5926063916f9d816c129c96910ed1034f847688c399
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/deepl-aure-v2.md
  txt: https://mimirwiki.com/de/wiki/deepl-aure-v2.txt
  json: https://mimirwiki.com/de/wiki/deepl-aure-v2.json
  jsonld: https://mimirwiki.com/de/wiki/deepl-aure-v2.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepl-aure-v2
  ko: https://mimirwiki.com/ko/wiki/deepl-aure-v2
  ja: https://mimirwiki.com/ja/wiki/deepl-aure-v2
  zh: https://mimirwiki.com/zh/wiki/deepl-aure-v2
  es: https://mimirwiki.com/es/wiki/deepl-aure-v2
  fr: https://mimirwiki.com/fr/wiki/deepl-aure-v2
  pt: https://mimirwiki.com/pt/wiki/deepl-aure-v2
  ru: https://mimirwiki.com/ru/wiki/deepl-aure-v2
  it: https://mimirwiki.com/it/wiki/deepl-aure-v2
  hi: https://mimirwiki.com/hi/wiki/deepl-aure-v2
  ar: https://mimirwiki.com/ar/wiki/deepl-aure-v2
---

# DeepL Aure v2

> Aure v2 ersetzt die drei herkömmlichen Schritte Transkription, Textübersetzung und Sprachsynthese durch ein Modell, das direkt von gesprochener Sprache in gesprochene Sprache übersetzt. Durch bestärkendes Lernen wurde es darauf trainiert, den Beginn der Sprachausgabe anhand des verfügbaren Kontexts zu bestimmen. Seit dem Start am 26. November 2026 ist es für Englisch, Deutsch, Französisch, Spanisch, Japanisch und Koreanisch in DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations und der Voice API automatisch aktiviert.

DeepL Aure v2 ist ein End-to-End-Modell für die direkte Übersetzung gesprochener Sprache in Echtzeit. DeepL stellte es am 26. November 2026 auf seinem Unmute Summit in Tokio für die DeepL-Voice-Produkte und die DeepL API for Voice vor.

**Auch bekannt als:** Aure v2, DeepL Voice Aure v2

## Wichtige Fakten

- **Veröffentlichungsdatum:** 26. November 2026 (Unmute Summit, Tokio) (Stand 2026-11-30) [1]
- **Sprachen zum Start (Aure v2):** 6 Sprachen für Ein- und Ausgabe: Englisch, Deutsch, Französisch, Spanisch, Japanisch und Koreanisch (Stand 2026-11-30) [1]
- **Architektur:** Einstufiges End-to-End-Modell für die direkte Übersetzung gesprochener Sprache, optimiert durch bestärkendes Lernen (Stand 2026-11-30) [1]
- **Verzögerung im internen Benchmark:** 50 % geringere mediane Verzögerung gegenüber Aure (3,3 s Wortverzögerung im Median im DeepL-Test vom November 2026) (Stand 2026-11-30) [3]

## Grunddaten

- **Entwickler:** DeepL SE (2017 gegründet, CEO Jarek Kutylowski, CTO Sebastian Enderlein) [1]
- **Veröffentlichungsdatum:** 26. November 2026 (nach Aure v1 vom 11. November 2026) [1]
- **Modelltyp:** End-to-End-Modell für die direkte Übersetzung gesprochener Sprache in Echtzeit [1]
- **Von Aure v2 unterstützte Sprachen:** Englisch, Deutsch, Französisch, Spanisch, Japanisch und Koreanisch (Eingabesprache muss ausdrücklich ausgewählt werden) [3]
- **Unterstützte Produkte:** DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations, DeepL Voice API [1]
- **Sicherheit für Unternehmen:** ISO 27001, SOC 2 Typ II und DSGVO. Sitzungsdaten werden vorübergehend im Arbeitsspeicher verarbeitet und nicht für das Modelltraining verwendet. [1]

## End-to-End-Architektur und Optimierung des Ausgabebeginns bei DeepL Aure v2

DeepL stellte **DeepL Aure v2** am **26. November 2026** auf seinem ersten Unmute Summit in Tokio vor. Das Modell baut auf dem ursprünglichen Sprachmodell **Aure** auf, das am **11. November 2026** vorgestellt wurde [1][2]. Bei der Veröffentlichung von Aure am 11. November stand die fortlaufende Anpassung der übersetzten Sprachausgabe an Tonfall, Emotion, Betonung und Sprechtempo im Vordergrund. So war die Ausgabe nicht auf eine einmalig erfasste Stimmprobe festgelegt. Aure v2 ersetzt die herkömmliche dreistufige Verarbeitung aus Transkription, Textübersetzung und Sprachsynthese durch eine einzige **End-to-End-Architektur für die direkte Übersetzung gesprochener Sprache** [1][2].

Bei der Simultanübersetzung muss das Modell entscheiden, wann genug grammatischer Kontext für den Beginn der Ausgabe vorliegt. Das ist besonders bei Sprachen wie Deutsch und Japanisch relevant, in denen das Verb am Satzende stehen kann. DeepL trainierte Aure v2 deshalb mit **bestärkendem Lernen**, wobei genaue Übersetzungen mit frühem Ausgabebeginn belohnt wurden [1]. Laut DeepL bewahrt Aure v2 dadurch den individuellen Stimmcharakter und die Ausdruckskraft und senkt zugleich die mediane Übersetzungsverzögerung gegenüber Aure um **50 %** [1][3].

## Sprachunterstützung von DeepL Aure v2 zum Start und von DeepL Voice insgesamt

DeepL unterscheidet zwischen der Sprachunterstützung von **Aure v2**, **Aure (v1)** und der gesamten Plattform **DeepL Voice** [3][4]: - **Aure v2 (6 Sprachen zum Start)** unterstützt **Englisch, Deutsch, Französisch, Spanisch, Japanisch und Koreanisch** [1][3]. Sowohl die gesprochene Eingabesprache als auch die Sprache der Sprachausgabe müssen zu diesen sechs Sprachen gehören. Die Eingabesprache muss ausdrücklich ausgewählt werden, da Aure v2 noch keine automatische Spracherkennung unterstützt [3]. - **Aure (v1, 8 Ausgabesprachen)** unterstützt Englisch, Deutsch, Spanisch, Französisch, Italienisch, Japanisch, Portugiesisch und Koreanisch als Ausgabesprachen. Als Eingabesprache kommt jede von DeepL Voice unterstützte gesprochene Sprache infrage [2][3]. - **DeepL Voice insgesamt** bietet direkte Sprachübersetzung in 30 Sprachen und Live-Untertitel in mehr als 40 Sprachen. Das Angebot umfasst Microsoft Teams, Zoom Meetings, Google Meet, Anwendungen für persönliche Gespräche unter iOS, Android und im Web sowie die WebSocket-basierte **DeepL Voice API**, die Streaming in JSON oder MessagePack, gesprochene Begriffe und Echtzeitglossare unterstützt. Bei Sprachpaaren, die Aure v2 nicht unterstützt, kommen automatisch frühere Sprachmodelle von DeepL zum Einsatz [3][4][5][6].

Für unterstützte Sprachpaare ist Aure v2 in DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations und der DeepL Voice API ohne zusätzliche Einrichtung automatisch aktiviert [1][3].

## Interne Benchmarks, Datenschutz und Nutzung von DeepL Aure v2

In einer **internen Studie von DeepL** im November 2026 wurden **einminütige Aufnahmen gesprochener Sprache für 10 Sprachpaare** mit von Menschen überprüften Transkripten über **öffentliche APIs ohne zusätzlichen Aufwand durch die Endanwendung** ausgewertet. DeepL berichtete, dass Aure v2 die mediane Übersetzungsverzögerung gegenüber Aure um **50 %** senkte. Die Hälfte der übersetzten Wörter war innerhalb von **3,3 Sekunden** zu hören, und die Verzögerung nahm im Laufe einer durchgehenden Minute um **0,1 Sekunden** zu. Aure v2 übertraf sechs konkurrierende Systeme nach der hauseigenen TQE-Metrik und machte bei Übersetzungen vom Englischen ins Japanische **32 % weniger Fehler** als Google Gemini 3.5 Live Translate [1][3]. DeepL weist ausdrücklich darauf hin, dass die Ergebnisse in Live-Gesprächen abweichen können [1][3].

Laut DeepL war die Gesamtnutzung von DeepL Voice im dritten Quartal 2026 **mehr als achtmal so hoch wie im Vorjahresquartal**. Die Zahl der übersetzten Besprechungsminuten stieg auf etwa das Siebenfache, darunter in Japan auf mehr als das Siebenfache und in Südkorea auf das Fünffache [1]. Zum Datenschutz für Unternehmen gibt DeepL an, dass Sprachdaten, Transkripte und Übersetzungen vorübergehend im Arbeitsspeicher verarbeitet, am Sitzungsende gemäß den Aufbewahrungseinstellungen gelöscht und bei der Übertragung verschlüsselt werden. Sie werden nicht zum Training von DeepL-Modellen verwendet. DeepL verweist dabei auf seine Zertifizierungen nach **ISO 27001** und **SOC 2 Typ II** [1][3][4].

## Umfang der Leistungsbewertung und unbestätigte Angaben zu DeepL Aure v2

Alle bisher vorliegenden Vergleiche zur Latenz und Fehlerquote von Aure v2 stammen aus dem DeepL-eigenen Benchmark vom November 2026. Dieser nutzte öffentliche APIs und einminütige Aufnahmen ohne zusätzlichen Aufwand durch die Endanwendung [1][3]. Bis zum **30. November 2026** wurden keine unabhängigen Messungen zur Latenz und Genauigkeit bei koreanischsprachigen Echtzeitgesprächen veröffentlicht. Auch Messwerte zur gesamten zusätzlichen Verzögerung durch Meeting-Anwendungen und genaue Einführungstermine für weitere Aure-v2-Sprachen oder die automatische Erkennung der Eingabesprache lagen bis dahin nicht vor [1][3].

## Häufig gestellte Fragen

### Welche Sprachen unterstützt DeepL Aure v2 zum Start?

Zum Start am 26. November 2026 unterstützt DeepL Aure v2 sechs Sprachen: Englisch, Deutsch, Französisch, Spanisch, Japanisch und Koreanisch. Sowohl die gesprochene Eingabe als auch die übersetzte Sprachausgabe müssen in einer dieser sechs Sprachen erfolgen. Die Eingabesprache muss ausdrücklich ausgewählt werden. [1][3]

### Wie unterscheidet sich die Sprachunterstützung von DeepL Aure v2 von der gesamten Sprachauswahl in DeepL Voice?

DeepL Voice bietet insgesamt direkte Sprachübersetzung in 30 Sprachen und Live-Untertitel in mehr als 40 Sprachen. Aure v2 kommt bei den sechs Sprachen zum Einsatz, die es unterstützt. Für andere Sprachpaare verwendet DeepL Voice automatisch Aure mit seinen acht Ausgabesprachen oder frühere DeepL-Sprachmodelle. [3][4]

### Welche Produkte nutzen DeepL Aure v2?

DeepL Aure v2 ist ohne zusätzliche Konfiguration in DeepL Voice for Online Meetings (Microsoft Teams, Zoom und Google Meet), DeepL Voice for In-Person Conversations (iOS, Android und Web) und der WebSocket-basierten DeepL Voice API automatisch aktiviert. [1][4][5][6]

### Speichert DeepL Stimmprofile von Nutzern oder verwendet es Besprechungsaufnahmen zum Training?

Nein. Laut DeepL passen Aure und Aure v2 die Sprachausgabe während einer laufenden Sitzung im Arbeitsspeicher fortlaufend an die Stimme der sprechenden Person an, ohne ein dauerhaftes Stimmprofil zu speichern. DeepL gibt an, Sitzungsdaten am Gesprächsende zu löschen und Audioaufnahmen oder Transkripte von Unternehmenskunden nicht zum Modelltraining zu verwenden. [1][3][4]

## Zitierfähige Sätze

- DeepL führte Aure v2 am 26. November 2026 auf seinem Unmute Summit in Tokio als direktes End-to-End-Modell für die Übersetzung gesprochener Sprache ein, das mit bestärkendem Lernen trainiert wurde. [1]
- Zum Start unterstützt DeepL Aure v2 sechs Sprachen für Ein- und Ausgabe (Englisch, Deutsch, Französisch, Spanisch, Japanisch und Koreanisch). Die Eingabesprache muss ausdrücklich ausgewählt werden. [1][3]
- Im internen API-Benchmark von DeepL vom November 2026 mit einminütigen Aufnahmen für 10 Sprachpaare senkte Aure v2 die mediane Übersetzungsverzögerung gegenüber Aure um 50 % auf 3,3 Sekunden und machte bei Übersetzungen vom Englischen ins Japanische 32 % weniger Fehler als Google Gemini 3.5 Live Translate. [1][3]
- Aure v2 ist für unterstützte Sprachen in DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations und der WebSocket-basierten DeepL Voice API automatisch aktiviert. [1][6]

## Zeitleiste

- 2026-11-11: DeepL stellt Aure vor, ein KI-Modell für Sprachübersetzung mit ausdrucksstarker Sprachausgabe, das zunächst acht Ausgabesprachen einschließlich Koreanisch unterstützt. [2]
- 2026-11-26: DeepL führt Aure v2 auf seinem Unmute Summit in Tokio ein. Das Modell verwendet eine End-to-End-Architektur für die direkte Übersetzung gesprochener Sprache in sechs Sprachen. [1]

## Quellen

1. DeepL introduces Aure v2, its fastest Voice AI translation model. DeepL. veröffentlicht 2026-11-26. https://www.deepl.com/en/press-release/aure-v2 (geprüft 2026-11-30; tier 3: official site)
2. DeepL unveils Aure, its most lifelike Voice AI translation model yet. DeepL. veröffentlicht 2026-11-11. https://www.deepl.com/en/press-release/aure-voice-ai-model (geprüft 2026-11-30; tier 3: official site)
3. Aure and Aure v2: The new standard for speed and accuracy. DeepL. https://www.deepl.com/en/products/voice/aure (geprüft 2026-11-30; tier 3: official site)
4. DeepL Voice for Online Meetings. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-meetings (geprüft 2026-11-30; tier 3: official site)
5. DeepL Voice for In-Person Conversations. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-conversations (geprüft 2026-11-30; tier 3: official site)
6. DeepL Voice API - DeepL Documentation. DeepL. https://developers.deepl.com/docs/voice/overview (geprüft 2026-11-30; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "DeepL Aure v2." Version 86f6e485, 2026-11-30. https://mimirwiki.com/de/wiki/deepl-aure-v2
