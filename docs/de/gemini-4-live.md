---
title: "Gemini 4 Live"
subtitle: "KI-Modell von Google DeepMind für Sprachdialoge und multimodale Verarbeitung in Echtzeit"
canonical_url: https://mimirwiki.com/de/wiki/gemini-4-live
language: de
page_class: entity
revision_sha256: ded695e6425da872ea95324b05fadf702c890713d353d60c14117fce9d9b1333
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/gemini-4-live.md
  txt: https://mimirwiki.com/de/wiki/gemini-4-live.txt
  json: https://mimirwiki.com/de/wiki/gemini-4-live.json
  jsonld: https://mimirwiki.com/de/wiki/gemini-4-live.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-4-live
  ko: https://mimirwiki.com/ko/wiki/gemini-4-live
  ja: https://mimirwiki.com/ja/wiki/gemini-4-live
  zh: https://mimirwiki.com/zh/wiki/gemini-4-live
  es: https://mimirwiki.com/es/wiki/gemini-4-live
  fr: https://mimirwiki.com/fr/wiki/gemini-4-live
  pt: https://mimirwiki.com/pt/wiki/gemini-4-live
  ru: https://mimirwiki.com/ru/wiki/gemini-4-live
  it: https://mimirwiki.com/it/wiki/gemini-4-live
  hi: https://mimirwiki.com/hi/wiki/gemini-4-live
  ar: https://mimirwiki.com/ar/wiki/gemini-4-live
---

# Gemini 4 Live

> Gemini 4 Live ist das multimodale KI-Modell von Google DeepMind für Sprachdialoge in Echtzeit. Es erschien am 2. Dezember 2026 zusammen mit dem eigenständigen Modell Gemini 4 Live Translate. Google nennt 0,39 Sekunden bis zur ersten Audioausgabe, einstellbare Denkstufen, proaktive Videoanalyse und mehr als 2.000 voreingestellte Stimmen. Das Angebot umfasst Google AI Studio, die Gemini Live API, die Gemini-App, Search Live und Antigravity.

Gemini 4 Live ist ein KI-Modell für Sprachdialoge und multimodale Verarbeitung in Echtzeit, das Google und Google DeepMind am 2. Dezember 2026 als Teil der Modellfamilie Gemini 4 Audio ankündigten. Es wurde zusammen mit dem eigenständigen Modell Gemini 4 Live Translate für die Übersetzung von gesprochener Sprache in gesprochene Sprache vorgestellt. Gemini 4 Live verarbeitet laufend eingehende Audiodaten, Bilder, Videos und Texte und gibt gesprochene Antworten mit geringer Latenz aus. Nach Angaben von Google verkürzt Gemini 4 Live die Wartezeit bis zur ersten Audioausgabe auf 0,39 Sekunden und ist damit mehr als dreimal so schnell wie Gemini 3.8 Live. Neu sind einstellbare Denkstufen, eine proaktive Videofunktion und mehr als 2.000 voreingestellte Stimmen für Entwickler. Beide Modelle versehen erzeugte Audiodaten mit nicht wahrnehmbaren SynthID-Wasserzeichen und werden schrittweise in Endnutzerprodukten sowie als Vorschau über Entwickler-APIs bereitgestellt.

**Auch bekannt als:** Gemini 4 Audio, Gemini 4 Live Translate, gemini-4-live

## Wichtige Fakten

- **Ankündigung:** 2026-12-02 [1]
- **Zeit bis zur ersten Audioausgabe:** 0,39 Sekunden (Google-Benchmark) (Stand 2026-12-03) [1]
- **Kontextfenster:** Bis zu 128.000 Eingabe- und 64.000 Ausgabetokens (Stand 2026-12-03) [2]
- **Ergebnis in Tau Voice v2:** 79,6 % bei hoher Denkstufe (zuvor 65,1 %) (Stand 2026-12-03) [1]
- **Voreingestellte Stimmen für Entwickler:** Mehr als 2.000 Stimmen (Stand 2026-12-03) [1]

## Grunddaten

- **Entwickler:** Google DeepMind [2]
- **Modellfamilie:** Gemini 4 Audio (Live und Live Translate) [2]
- **Technische Grundlage:** Gemini 3 Pro mit Erweiterungen aus Gemini 4 Hydrogen [2]
- **Eingabemodalitäten in Echtzeit:** Audio, Bilder, Video, Text [2]
- **Ausgabemodalitäten:** Audio und Text (Audio mit SynthID-Wasserzeichen) (Stand 2026-12-03) [1]
- **API-Transport:** Zustandsbehaftete WebSocket-Verbindung (WSS), PCM-Eingabe mit 16 kHz und PCM-Ausgabe mit 24 kHz [3]
- **Wissensstand:** Januar 2025 [2]
- **Begleitmodell:** Gemini 4 Live Translate (mehr als 70 Sprachen, ausschließlich Audioeingabe) [2]
- **Verfügbarkeit:** Gemini-App, Search Live, Antigravity, AI Studio, Gemini Live API (Stand 2026-12-03) [2]

## Gemini 4 Live im Überblick und Modellarchitektur

Gemini 4 Live ist das Audiomodell von Google DeepMind für Sprachdialoge in Echtzeit innerhalb der Modellreihe [Google Gemini](https://mimirwiki.com/de/wiki/google-gemini). Zusammen mit dem Übersetzungsmodell Gemini 4 Live Translate wird es in einer gemeinsamen Modellkarte unter dem Namen **Gemini 4 Audio** geführt.[1][2] Das am 2. Dezember 2026 angekündigte Gemini 4 Live ist der Nachfolger von Gemini 3.8 Live. Gemini 4 Live Translate folgt auf Gemini 3.5 Live Translate.[1]

Laut der Modellkarte von Google DeepMind basieren die Modelle der Familie Gemini 4 Audio hauptsächlich auf Gemini 3 Pro und übernehmen zusätzliche Funktionen aus Gemini 4 Hydrogen. Ihr Wissensstand reicht bis Januar 2025.[2] Gemini 4 Live verarbeitet Audio, Bilder, Video und Text in einem Kontextfenster von bis zu 128.000 Tokens und erzeugt Audio- und Textausgaben mit bis zu 64.000 Tokens.[2] Sitzungen in der Gemini Live API laufen über eine zustandsbehaftete WebSocket-Verbindung (`WSS`). Diese nimmt PCM-Rohdaten im 16-Bit-Little-Endian-Format mit 16 kHz, bis zu ein JPEG-Bild pro Sekunde sowie Text entgegen und gibt PCM-Rohdaten im 16-Bit-Little-Endian-Format mit 24 kHz zurück.[3]

## Latenz, Denkstufen, Stimmen und proaktive Videofunktion von Gemini 4 Live

Gemini 4 Live ist darauf ausgelegt, die Wartezeit bis zum Beginn einer gesprochenen Antwort zu verkürzen. In seiner Ankündigung vom 2. Dezember 2026 gab Google an, dass die Zeit bis zur ersten Audioausgabe bei Gemini 4 Live 0,39 Sekunden beträgt. Bei Gemini 3.8 Live lag sie bei mehr als einer Sekunde.[1] Die 0,39 Sekunden geben an, wie lange es in Googles Test bis zum Sprechbeginn dauerte. Der Wert erfasst weder die Zeit bis zum Ende der Antwort noch eine garantierte Ende-zu-Ende-Latenz für beliebige Netzwerke und Geräte.[1][5]

Entwickler können die Denkstufe von Gemini 4 Live so einstellen, dass das Modell in einfachen Gesprächssituationen schnell antwortet und bei mehrstufigen Anfragen gründlicher schlussfolgert.[1][7] Sind im Hintergrund Werkzeugaufrufe erforderlich, kann das Modell der sprechenden Person sofort antworten und das Gespräch fortsetzen, während es die Aufrufe parallel ausführt.[1] Für die hohe Denkstufe meldete Google im Benchmark Tau Voice v2 ein Ergebnis von 79,6 % gegenüber 65,1 % bei Gemini 3.8 Live.[1]

Zur Anpassung der Sprachausgabe ergänzte Google in Google AI Studio und der Gemini Live API mehr als 2.000 voreingestellte ausdrucksstarke Stimmen für Gemini 4 Live und Gemini 4 Live Translate. In der Gemini-App kamen Stimmen mit landestypischen Akzenten für die Vereinigten Staaten, das Vereinigte Königreich, Indien, Indonesien, Südkorea und Brasilien hinzu.[1][7] Die Nachbildung individueller Stimmen mit Gemini 4 Live steht Gemini-API-Projekten der Stufe 3 zur Verfügung. Dabei wird die mündliche Einwilligung überprüft und es gelten Schutzvorkehrungen.[1]

Gemini 4 Live führt außerdem eine **proaktive Videofunktion** ein, die sich in Google AI Studio per Schalter aktivieren lässt und in der Gemini Live API als Vorschau verfügbar ist.[1] Damit kann ein Agent eine laufende Kamera- oder Bildschirmübertragung verfolgen und bei einer relevanten visuellen Veränderung selbstständig sprechen.[1][7] Google nannte als Beispiel den visuellen Assistenzdienst Aira, der einen Prototyp testet, um blinden und sehbehinderten Menschen ihre Umgebung und neu ins Kamerabild gelangende Gegenstände zu beschreiben.[1][7] Google DeepMind prüfte die proaktive Videofunktion mit OmniInteract sowie den Teilmengen WEB und EGO, die 82,7 % der Dialogbeiträge in ProactiveVideoQA ausmachen. Google meldete dabei Spitzenwerte unter den Systemen, die laufende Datenströme verarbeiten können.[1][5]

## Gemini 4 Live im Vergleich mit Gemini 4 Live Translate

Gemini 4 Live und Gemini 4 Live Translate nutzen dieselbe Infrastruktur der Gemini Live API und werden in derselben Modellkarte zu Gemini 4 Audio beschrieben. Sie erfüllen unterschiedliche Aufgaben.[2][4] Die Entwicklerdokumentation beschreibt einen Live Agent auf Basis von `gemini-4-live` als multimodalen Assistenten mit abwechselnden Gesprächsbeiträgen, der sich beim Sprechen unterbrechen lässt und Funktionsaufrufe sowie die Google-Suche unterstützt. `gemini-4-live-translate` arbeitet als Dolmetscher für einen kontinuierlichen Audiostrom, verarbeitet ausschließlich Audioeingaben und unterstützt keine Werkzeugaufrufe.[4]

| Merkmal | Gemini 4 Live (`gemini-4-live`) | Gemini 4 Live Translate (`gemini-4-live-translate`) |
| --- | --- | --- |
| Hauptaufgabe | Multimodaler Dialogassistent | Echtzeit-Dolmetscher mit gesprochener Ein- und Ausgabe |
| Interaktionsmodus | Abwechselnde Gesprächsbeiträge mit der Möglichkeit, die laufende Ausgabe zu unterbrechen | Kontinuierlicher Datenstrom ohne Abwarten einzelner Gesprächsbeiträge |
| Eingabemodalitäten | Audio, Bilder, Video, Text (bis zu 128.000 Tokens) | Nur Audio (bis zu 128.000 Tokens) |
| Werkzeugnutzung | Funktionsaufrufe, Google-Suche, Systemanweisungen | Ausschließlich Übersetzung (Systemanweisungen, keine Werkzeuge) |
| Sprachumfang | 70 unterstützte Sprachen | Mehr als 70 Sprachen |

Nach Angaben von Google verkürzt Gemini 4 Live Translate die Wartezeit bis zum Beginn der Übersetzung (Start Offset) von über drei auf unter zwei Sekunden und ergänzt eine automatische Echoreduktion bei der Wiedergabe über Lautsprecher und tragbare Geräte.[1][7] Für den Evaluierungsbericht von Google DeepMind wurde Gemini 4 Live Translate anhand von 1.500 Sprachsegmenten in 12 Sprachpaaren aus FLORAS, ACL 60/60 und MCIF mit Gemini 3.5 Live Translate, OpenAI GPT Realtime Translate, OpenAI GPT Live 1 und Qwen 3.8 LiveTranslate verglichen. Der Vergleich umfasste AutoMQM, UTMOSv2, WavLM Similarity and Consistency, Start Offset und S2S ASR-StreamYAAL.[6]

## Verfügbarkeit, Sicherheit und aktueller Stand von Gemini 4 Live

Die schrittweise Bereitstellung von Gemini 4 Live begann am 2. Dezember 2026. Die Einführung in Endnutzerprodukten erfolgte getrennt von der Bereitstellung als API-Vorschau für Entwickler.[1][2] Mit Stand vom 3. Dezember 2026 ist Gemini 4 Live in der Gemini-App und in [Google Antigravity](https://mimirwiki.com/de/wiki/google-antigravity-cli) verfügbar, dort in der Desktop-App und im Sprachmodus der Kommandozeilenschnittstelle (CLI). In Search Live wird das Modell schrittweise mit visuellen Antworten auf dem Bildschirm in Echtzeit eingeführt. In Google AI Studio und der Gemini Live API ist es als Vorschau verfügbar.[1][2] Gemini 4 Live Translate wird schrittweise in der Google-Übersetzer-App für Android und iOS, in Google Meet für berechtigte Google-AI-Abonnenten, in Google AI Studio und in der Gemini Live API bereitgestellt.[1][2] Beide Modelle sind für Googles intelligente Brillen vorgesehen, die am 10. Dezember 2026 auf den Markt kommen sollen. Live Translate soll dort zunächst in den Vereinigten Staaten und Südkorea verfügbar sein. Für Gemini für Unternehmen ist die Bereitstellung beider Modelle über eine API geplant.[1][7] Zu den Integrationen für Echtzeittelefonie und Streaming zählen LiveKit, Agora und Stream.[1][3]

Alle Audioausgaben von Gemini 4 Live und Gemini 4 Live Translate tragen ein nicht wahrnehmbares SynthID-Wasserzeichen, mit dem sich KI-generierte Sprache erkennen lässt.[1][7] Bei der Bewertung von Gemini 4 Audio im Rahmen des Frontier Safety Framework stützte sich Google DeepMind auf Evaluierungen von Gemini 3.7 Flash und Gemini 4 Hydrogen. Keines der beiden Modelle erreichte eine der überwachten oder kritischen Fähigkeitsschwellen (Tracked or Critical Capability Levels, T/CCLs). Google kam zu dem Schluss, dass Gemini 4 Audio voraussichtlich ebenfalls keine dieser Schwellen erreicht.[2] Mit Stand vom 3. Dezember 2026 waren die Termine für die allgemeine Verfügbarkeit der API und der Unternehmensangebote, die Genauigkeit im praktischen Einsatz je Sprache und unabhängige Latenzmessungen durch Dritte noch nicht bestätigt.[1][2]

## Häufig gestellte Fragen

### Worin unterscheiden sich Gemini 4 Live und Gemini 4 Live Translate?

Gemini 4 Live ist ein multimodaler Assistent für Dialoge mit abwechselnden Gesprächsbeiträgen. Er verarbeitet Audio, Video, Bilder und Text und unterstützt Werkzeugaufrufe. Gemini 4 Live Translate ist ein eigenständiger Echtzeit-Dolmetscher für mehr als 70 Sprachen, der einen kontinuierlichen Audiostrom verarbeitet und keine Werkzeugaufrufe unterstützt. [2][4]

### Was misst die von Google angegebene Latenz von 0,39 Sekunden für Gemini 4 Live?

Die 0,39 Sekunden messen die Zeit bis zur ersten Audioausgabe, also die Verzögerung bis zum Sprechbeginn des Modells in Googles Benchmarkvergleich mit Gemini 3.8 Live. Die Angabe erfasst weder die Dauer bis zum Ende der Antwort noch eine garantierte Latenz für alle Netzwerke und Geräte. [1][5]

### Was ist die proaktive Videofunktion von Gemini 4 Live?

Die proaktive Videofunktion lässt sich in Google AI Studio per Schalter aktivieren und ist in der Gemini Live API als Vorschau verfügbar. Damit kann Gemini 4 Live eine laufende Kamera- oder Bildschirmübertragung verfolgen und bei relevanten visuellen Veränderungen selbstständig sprechen. [1][7]

### Wo können Entwickler und Endnutzer im Dezember 2026 auf Gemini 4 Live zugreifen?

Gemini 4 Live ist in der Gemini-App und in Antigravity verfügbar, wird schrittweise in Search Live eingeführt und steht in Google AI Studio und der Gemini Live API als Vorschau bereit. Angekündigt sind außerdem der API-Zugang über Gemini für Unternehmen und die Unterstützung für intelligente Brillen, die am 10. Dezember 2026 auf den Markt kommen sollen. [1][2]

### Tragen die Audioausgaben von Gemini 4 Live ein Wasserzeichen?

Ja. Laut Google enthält jeder von Gemini 4 Live oder Gemini 4 Live Translate erzeugte Audiostrom ein nicht wahrnehmbares SynthID-Wasserzeichen, mit dem sich KI-generierte Sprache erkennen lässt. [1][7]

## Zitierfähige Sätze

- Google und Google DeepMind kündigten Gemini 4 Live und Gemini 4 Live Translate am 2. Dezember 2026 mit der gemeinsamen Modellkarte zu Gemini 4 Audio an. [1][2]
- Nach Angaben von Google verkürzt Gemini 4 Live die Wartezeit bis zur ersten Audioausgabe auf 0,39 Sekunden und ist damit mehr als dreimal so schnell wie Gemini 3.8 Live. [1]
- Gemini 4 Live verarbeitet Audio-, Bild-, Video- und Texteingaben in einem Kontextfenster von bis zu 128.000 Tokens und erzeugt Ausgaben mit bis zu 64.000 Tokens. Der Wissensstand reicht bis Januar 2025. [2]
- Bei hoher Denkstufe erreichte Gemini 4 Live laut Google 79,6 % im Benchmark Tau Voice v2 gegenüber 65,1 % bei Gemini 3.8 Live. [1]
- Gemini 4 Live Translate verarbeitet kontinuierliche Datenströme mit reiner Audioeingabe in mehr als 70 Sprachen und verkürzt laut Google die Wartezeit bis zum Beginn der Übersetzung von über drei auf unter zwei Sekunden. [1][4]
- Jeder von Gemini 4 Live oder Gemini 4 Live Translate erzeugte Audiostrom trägt ein nicht wahrnehmbares SynthID-Wasserzeichen. [1][7]

## Zeitleiste

- 2025-01: In der Modellkarte zu Gemini 4 Audio dokumentierter Stichtag für den Wissensstand. [2]
- 2026-12-02: Google und Google DeepMind kündigen Gemini 4 Live und Gemini 4 Live Translate an, veröffentlichen die Modellkarte zu Gemini 4 Audio und die Evaluierungsberichte und beginnen mit der schrittweisen Einführung in Produkten und als API-Vorschau. [1][2][5][6]
- 2026-12-10: Geplanter Marktstart der intelligenten Brillen von Google mit integriertem Gemini 4 Live und Gemini 4 Live Translate. [1][7]

## Quellen

1. Introducing Gemini 4 Live and Gemini 4 Live Translate. Google. veröffentlicht 2026-12-02. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ (geprüft 2026-12-03; tier 3: official site)
2. Gemini 4 Audio - Model Card - Google DeepMind. Google DeepMind. veröffentlicht 2026-12-02. https://deepmind.google/models/model-cards/gemini-4-audio/ (geprüft 2026-12-03; tier 3: official site)
3. Gemini Live API overview - Google AI Studio. Google. https://aistudio.google.com/docs/live-api.md (geprüft 2026-12-03; tier 3: official site)
4. Live translation with Gemini Live API - Google AI Studio. Google. https://aistudio.google.com/docs/live-api/live-translate.md (geprüft 2026-12-03; tier 3: official site)
5. Gemini 4 Audio (Live) Model Evaluation. Google DeepMind. veröffentlicht 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-model-evaluation.pdf (geprüft 2026-12-03; tier 3: official site)
6. Gemini 4 Audio (Live Translate) Model Evaluation. Google DeepMind. veröffentlicht 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf (geprüft 2026-12-03; tier 3: official site)
7. Google says its new Gemini 4 voice model is faster, and can speak before you do. The Verge. veröffentlicht 2026-12-02. https://www.theverge.com/tech/1048977/google-gemini-4-live-launch (geprüft 2026-12-03; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Gemini 4 Live." Version ded695e6, 2026-12-03. https://mimirwiki.com/de/wiki/gemini-4-live
