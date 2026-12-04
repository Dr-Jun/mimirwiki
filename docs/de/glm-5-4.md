---
title: "GLM-5.4"
subtitle: "Multimodales Sprachmodell von Z.ai mit Loop-Transformer-Architektur für Programmierung und schlussfolgerndes Denken"
canonical_url: https://mimirwiki.com/de/wiki/glm-5-4
language: de
page_class: entity
revision_sha256: ac49280b30307a372a30b6ba0467e24972d362c4ef3ad9651fd89a76f6de05d8
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/glm-5-4.md
  txt: https://mimirwiki.com/de/wiki/glm-5-4.txt
  json: https://mimirwiki.com/de/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/de/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

# GLM-5.4

> GLM-5.4 ist das multimodale Spitzenmodell von Z.ai für Softwareentwicklung, schlussfolgerndes Denken und agentenbasierte Aufgaben. Seine Loop-Transformer-Architektur nutzt 28 Schichten von GLM-5 in zwei Iterationen pro Vorwärtsdurchlauf. Das Modell unterstützt eine Million Kontexttokens, bis zu 128.000 Ausgabetokens und native Bildverarbeitung. Stand 3. Dezember 2026 ist es über die API von Z.ai, ZCode, AutoClaw, Vercel AI Gateway und Mistral Cloud verfügbar.

GLM-5.4 ist ein multimodales Spitzenmodell von Z.ai für Programmierung, schlussfolgerndes Denken und agentenbasierte Arbeitsabläufe. Es ist das erste GLM-Modell mit einer Loop-Transformer-Architektur. Laut der Entwicklerdokumentation von Z.ai verwendet GLM-5.4 bei jedem Vorwärtsdurchlauf 28 Schichten des Basismodells GLM-5 in zwei Iterationen. Es unterstützt ein Kontextfenster von einer Million Tokens und bis zu 128.000 Ausgabetokens und verarbeitet Text-, Bild-, Video- und Dateieingaben. Anfang Dezember 2026 wurde GLM-5.4 über die API von Z.ai, ZCode und AutoClaw sowie über Drittanbieterplattformen wie Vercel AI Gateway und Mistral Cloud bereitgestellt.

**Auch bekannt als:** GLM 5.4, zai/glm-5.4, Z.ai GLM-5.4

## Wichtige Fakten

- **Entwickler:** Z.ai [1]
- **Architektur:** Loop Transformer (28 Schichten, jeweils zweimal durchlaufen) [1]
- **Kontextfenster:** 1 Mio. Tokens (max. 128.000 Ausgabetokens) (Stand 2026-12-03) [1]
- **Preise bei Vercel AI Gateway:** Ab 1,40 US-Dollar pro Mio. Eingabetokens bzw. 4,40 US-Dollar pro Mio. Ausgabetokens (Stand 2026-12-03) [4]

## Grunddaten

- **Entwickler:** Z.ai [1]
- **Modellkennung:** glm-5.4 [1]
- **Architektur:** Loop Transformer [1]
- **Eingabemodalitäten:** Text, Bild, Video, Datei [1]
- **Ausgabemodalität:** Text [1]
- **Kontextlänge:** 1 Mio. Tokens (Stand 2026-12-03) [1]
- **Maximale Ausgabelänge:** 128.000 Tokens (Stand 2026-12-03) [1]
- **Verfügbarkeit über Partner:** Vercel AI Gateway, Mistral Cloud (Stand 2026-12-03) [2]

## Loop-Transformer-Architektur und technische Daten von GLM-5.4

GLM-5.4 ist das erste Modell von Z.ai mit einer Loop-Transformer-Architektur. Diese nutzt bei einem Vorwärtsdurchlauf 28 Schichten des Basismodells GLM-5 in zwei Iterationen, um die Tiefe der Schlussfolgerungen bei gleicher Parameterzahl zu erhöhen.[1][3] Laut der Dokumentation von Z.ai hält die Kombination aus wiederholter Schichtnutzung, optimiertem Key-Value-Caching (KV-Caching) und einem sparsamen Aufmerksamkeitsmechanismus (Sparse Attention) die Bereitstellungskosten bei einer Kontextlänge von einer Million Tokens und einer maximalen Ausgabelänge von 128.000 Tokens in Grenzen.[1]

In der API von Z.ai unterstützt GLM-5.4 unter der Modellkennung `glm-5.4` den Denkmodus (Thinking Mode), die fortlaufende Ausgabe von Nachrichten (Streaming), Funktionsaufrufe, Kontext-Caching und strukturierte Ausgaben etwa im JSON-Format.[1] Nach Angaben von Z.ai verlagert sich ein Teil der Schlussfolgerungen von expliziten Ausgabetokens in die implizite Verarbeitungstiefe der Schleife. Z.ai gibt einen Streaming-Durchsatz von bis zu 200 Tokens pro Sekunde außerhalb der Spitzenzeiten und 70 bis 80 Tokens pro Sekunde bei Spitzenlast an.[1][3]

## Multimodale Eingaben und erweiterte Codegenerierung in GLM-5.4

Der Vorgänger GLM-5.3 verarbeitete in AutoClaw ausschließlich Text. GLM-5.4 unterstützt neben Text-, Video- und Dateieingaben auch die native Bildverarbeitung. Dadurch kann ein einziges Modell Bildschirmfotos, Diagramme oder Entwürfe auswerten und darauf aufbauend Analysen durchführen oder Code erzeugen.[1][6] Über die Chat Completion API übergeben Entwickler Bilder in Inhaltsblöcken vom Typ `image_url` als URLs oder Base64-kodierte Daten-URLs.[1]

Z.ai bezeichnet GLM-5.4 als Einstieg in die erweiterte Codegenerierung (Generalized Coding). Diese erstreckt sich über die herkömmliche Softwareentwicklung hinaus auf die Erstellung und Bearbeitung von Videos, die Entwicklung von Spielen, die Erstellung von 3D-Szenen und mechanische Konstruktionsaufgaben nach Art von CAD.[1][3] Z.ai empfiehlt für die API die Einstellungen `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled` und `thinking.clear_thinking: false`.[1]

## Einführung im GLM Coding Plan von Z.ai, in ZCode und in AutoClaw

Z.ai stellte GLM-5.4 über seine Modell-API und die Abonnements Personal und Team des GLM Coding Plan bereit. Für Nutzer mit Wochensoll erhöhte Z.ai das verfügbare Wochenkontingent für GLM-5.4 auf das 1,5-Fache des Kontingents für GLM-5.3.[1] Am 1. Dezember 2026 veröffentlichte Z.ai ZCode v4.1.2. Damit lässt sich GLM-5.4 als Hauptagent verwenden, während für integrierte Unteragenten mit der Einstellung „Default“ automatisch GLM-5.3-Flash ausgewählt wird.[5]

Am 3. Dezember 2026 gab das AutoClaw-Team bekannt, dass GLM-5.4 in AutoClaw verfügbar sei. Das Team hob hervor, dass das Modell Bildschirmfotos von Webseiten oder Berichten direkt verarbeiten, die Dokumente eines gesamten Projekts ohne stapelweise Zusammenfassung in sein Kontextfenster von einer Million Tokens laden und seine eigenen Ausgaben wiederholt überprüfen kann.[6]

## Verfügbarkeit bei Drittanbietern und offene Fragen

Cloud- und Gateway-Drittanbieter kündigten Anfang Dezember 2026 den Zugang zu GLM-5.4 an.[2][3] Am 1. Dezember 2026 nahm Vercel GLM-5.4 in Vercel AI Gateway auf und unterstützte dabei die Weiterleitung von Anfragen ohne Datenaufbewahrung (Zero Data Retention, ZDR). Stand 3. Dezember 2026 nennt die Modellseite von Vercel AI Gateway Preise ab 1,40 US-Dollar pro Million Eingabetokens und 4,40 US-Dollar pro Million Ausgabetokens.[3][4]

Am 2. Dezember 2026 kündigte Mistral an, GLM-5.4 ab dem ersten Tag auf europäischer Infrastruktur über Mistral Cloud für Kunden bereitzustellen, die Programmieragenten entwickeln oder souveräne KI-Anwendungen betreiben. Mistral wies darauf hin, dass Mistral Cloud über eine gemeinsame API Modelle von Mistral und ausgewählte Drittanbietermodelle mit offenen Gewichten bereitstellt.[2] In den ausgewerteten Primärquellen waren bis zum 3. Dezember 2026 weder offizielle Veröffentlichungstermine und Lizenzbedingungen für herunterladbare Modellgewichte von GLM-5.4 noch unabhängige Wiederholungen der Benchmark-Tests durch Dritte bestätigt.[1][2]

## Häufig gestellte Fragen

### Was ist die in GLM-5.4 eingesetzte Loop-Transformer-Architektur?

Laut der Dokumentation von Z.ai verwendet der Loop Transformer von GLM-5.4 bei jedem Vorwärtsdurchlauf 28 Schichten des Basismodells GLM-5 in zwei Iterationen. Das ermöglicht tiefere Schlussfolgerungen bei gleicher Parameterzahl. [1][3]

### Wie groß ist das Kontextfenster von GLM-5.4 und welche Eingaben und Ausgaben unterstützt das Modell?

GLM-5.4 unterstützt ein Kontextfenster von einer Million Tokens und bis zu 128.000 Ausgabetokens. Das Modell verarbeitet Text-, Bild-, Video- und Dateieingaben und gibt Text aus. [1]

### Wo können Entwickler GLM-5.4 mit Stand vom 3. Dezember 2026 nutzen?

Entwickler können GLM-5.4 über die Modell-API von Z.ai, den GLM Coding Plan, ZCode und AutoClaw sowie über Drittanbieterplattformen wie Vercel AI Gateway (ab 1,40 US-Dollar pro Million Eingabetokens bzw. 4,40 US-Dollar pro Million Ausgabetokens) und Mistral Cloud nutzen. [1][2][4][5][6]

### Sind die Modellgewichte von GLM-5.4 mit Stand vom 3. Dezember 2026 öffentlich zum Download verfügbar?

Mistral Cloud gibt an, dass sein Katalog Modelle von Mistral und ausgewählte Drittanbietermodelle mit offenen Gewichten umfasst. Die ausgewertete Dokumentation von Z.ai nennt mit Stand vom 3. Dezember 2026 keine offiziellen Veröffentlichungstermine oder Vertriebsbedingungen für herunterladbare Dateien mit den Modellgewichten von GLM-5.4. [1][2]

## Zitierfähige Sätze

- GLM-5.4 ist das erste Spitzenmodell von Z.ai mit einer Loop-Transformer-Architektur, die 28 Schichten des Basismodells GLM-5 in zwei Iterationen nutzt. [1]
- GLM-5.4 unterstützt ein Kontextfenster von einer Million Tokens, bis zu 128.000 Ausgabetokens sowie Text-, Bild-, Video- und Dateieingaben. [1]
- Vercel nahm GLM-5.4 am 1. Dezember 2026 mit Unterstützung für Zero Data Retention in Vercel AI Gateway auf. Stand 3. Dezember 2026 lagen die angegebenen Preise bei mindestens 1,40 US-Dollar pro Million Eingabetokens bzw. 4,40 US-Dollar pro Million Ausgabetokens. [3][4]
- Mistral kündigte am 2. Dezember 2026 an, GLM-5.4 ab dem ersten Tag über Mistral Cloud auf europäischer Infrastruktur bereitzustellen. [2]
- Die am 1. Dezember 2026 veröffentlichte Version ZCode v4.1.2 kombiniert GLM-5.4 als Hauptagenten mit GLM-5.3-Flash für integrierte Unteragenten mit der Standardeinstellung. [5]
- Am 3. Dezember 2026 gab das AutoClaw-Team bekannt, dass GLM-5.4 als erstes Spitzenmodell mit nativer Bildverarbeitung in AutoClaw verfügbar sei. [6]

## Zeitleiste

- 2026-12-01: Vercel kündigt die Verfügbarkeit von GLM-5.4 in Vercel AI Gateway mit Zero Data Retention an. Z.ai veröffentlicht ZCode v4.1.2 mit Unterstützung für GLM-5.4. [3][5]
- 2026-12-02: Mistral kündigt an, GLM-5.4 ab dem ersten Tag über Mistral Cloud auf europäischer Infrastruktur bereitzustellen. [2]
- 2026-12-03: Das AutoClaw-Team kündigt die Einführung von GLM-5.4 in AutoClaw mit nativer Bildverarbeitung und einem Kontextfenster von einer Million Tokens an. [6]

## Quellen

1. GLM-5.4 - Overview - Z.AI DEVELOPER DOCUMENT. Z.ai. https://docs.z.ai/guides/llm/glm-5.4 (geprüft 2026-12-03; tier 3: official site)
2. GLM-5.4 is now available on Mistral Cloud, on day zero.. Mistral AI. veröffentlicht 2026-12-02. https://mistral.ai/news/glm-5-4/ (geprüft 2026-12-03; tier 3: official site)
3. GLM 5.4 now available on AI Gateway. Vercel. veröffentlicht 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (geprüft 2026-12-03; tier 3: official site)
4. GLM 5.4 API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/zai/glm-5.4 (geprüft 2026-12-03; tier 3: official site)
5. ZCode Releases & Updates | GLM-5.4 Coding Agent. Z.ai. veröffentlicht 2026-12-01. https://zcode.z.ai/en/changelog (geprüft 2026-12-03; tier 3: official site)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). veröffentlicht 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (geprüft 2026-12-03; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "GLM-5.4." Version ac49280b, 2026-12-03. https://mimirwiki.com/de/wiki/glm-5-4
