---
title: "FLUX 3.1 Image"
subtitle: "Von Black Forest Labs entwickeltes Modell zur textgesteuerten Bilderzeugung und Bildbearbeitung"
canonical_url: https://mimirwiki.com/de/wiki/flux-3-1-image
language: de
page_class: entity
revision_sha256: 526be303e623afbd5fc93ff9bc918cea2d32bf1e92bf9bb56f39c55019f855bc
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/flux-3-1-image.md
  txt: https://mimirwiki.com/de/wiki/flux-3-1-image.txt
  json: https://mimirwiki.com/de/wiki/flux-3-1-image.json
  jsonld: https://mimirwiki.com/de/wiki/flux-3-1-image.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-image
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-image
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-image
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-image
  es: https://mimirwiki.com/es/wiki/flux-3-1-image
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-image
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-image
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-image
  it: https://mimirwiki.com/it/wiki/flux-3-1-image
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-image
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-image
---

# FLUX 3.1 Image

> FLUX 3.1 Image ist ein Modell zur Bilderzeugung und Bildbearbeitung, das Black Forest Labs am 3. Dezember 2026 veröffentlicht hat. Es unterstützt Auflösungen von 1K (1 MP) bis 4K (16 MP), bis zu 10 Referenzbilder, gemalte Bearbeitungsmasken und bis zu 32 Begrenzungsrahmen. Die Preise pro Bild richten sich nach dem Modus (Fast oder Quality) und der Auflösungsstufe.

FLUX 3.1 Image ist ein Modell zur textgesteuerten Bilderzeugung und Bildbearbeitung, das Black Forest Labs (BFL) entwickelt und am 3. Dezember 2026 angekündigt hat. Es erzeugt und bearbeitet Bilder mit Auflösungen bis zu 4K (16 Megapixel), akzeptiert bis zu 10 Referenzbilder und lässt sich bei der Bearbeitung durch Textanweisungen, gemalte Schwarz-Weiß-Masken und strukturierte Begrenzungsrahmen steuern. Das Modell ist in den beiden Modi Fast und Quality über das Image Studio von Black Forest Labs, die BFL-API und Drittanbieter-Gateways wie OpenRouter und Vercel AI Gateway verfügbar.

**Auch bekannt als:** FLUX 3.1, flux-3.1-image

## Wichtige Fakten

- **Entwickler:** Black Forest Labs [1]
- **Ankündigungsdatum:** 2026-12-03 [1]
- **Maximale Auflösung:** 4K (16 Megapixel) [1]
- **Maximale Zahl der Referenzbilder:** 10 Eingabebilder [3]
- **API-Standardpreis bei 1K:** 0,015 US-Dollar (Fast) / 0,030 US-Dollar (Quality) (Stand 2026-12-04) [2]

## Grunddaten

- **Entwickler:** Black Forest Labs [1]
- **Veröffentlichungsdatum:** 2026-12-03 [1]
- **Modelltyp:** Modell zur Bilderzeugung und Bildbearbeitung [1]
- **API-Endpunkt:** POST /v1/flux-3.1-image [5]
- **Modi:** Fast und Quality [2]
- **Auflösungsstufen:** 6 Stufen: 1K, 1,5K, 2K, 2,5K, 3,5K, 4K [2]
- **Bearbeitungssteuerung:** Textanweisungen, gemalte Maske, Begrenzungsrahmen [4]
- **Referenzbilder:** Bis zu 10 Bilder [3]
- **Verfügbarkeit:** Image Studio, BFL-API, OpenRouter, Vercel [1]

## FLUX 3.1 Image im Überblick

Black Forest Labs stellte FLUX 3.1 Image am 3. Dezember 2026 vor. Das Modell erzeugt Bilder aus Text und kann bei der Bildbearbeitung mehrere Referenzbilder berücksichtigen.[1] Für die Bilderzeugung und -bearbeitung stehen sechs Auflösungsstufen von 1K (1 Megapixel) bis 4K (16 Megapixel), voreingestellte Videobildformate von `hd` bis `uhd` und frei wählbare exakte Pixelmaße zur Verfügung. Die Pixelmaße müssen nicht durch 16 teilbar sein.[2][3]

Laut der Dokumentation von Black Forest Labs unterstützt das Modell bis zu 10 Referenzbilder pro Anfrage, hexadezimale Farbcodes zum Umfärben sowie die Bearbeitung und Übersetzung von Text in Bildern. Für namentlich genannte Motive, Sehenswürdigkeiten und Arten kann es optional Webquellen heranziehen (`grounding`).[1][3] In der Ankündigung gab Black Forest Labs an, dass FLUX 3.1 Image Bilder mit 1 MP in 3 Sekunden und Bilder mit 16 MP in weniger als 15 Sekunden erzeugt. Das Unternehmen meldete zudem, dass das Modell in Elo-Ranglisten von Drittanbietern 14 Plätze vor FLUX 3 Image lag.[1]

## Bildbearbeitung mit FLUX 3.1 Image: Masken und Begrenzungsrahmen

FLUX 3.1 Image bietet drei Möglichkeiten zur Steuerung der Bildbearbeitung: Textanweisungen ohne Maske, gemalte Schwarz-Weiß-Masken und strukturierte Begrenzungsrahmen (Bounding Boxes).[4] Wenn `resolution` und `aspect_ratio` beide auf `match_first_image` gesetzt werden, bleiben die Abmessungen des primären Eingabebilds erhalten.[4]

| Steuerung | Parameter | Funktion |
| --- | --- | --- |
| Bearbeitung per Textanweisung | `prompt` | Verändert oder ergänzt Elemente oder passt ihren Stil an. Unbearbeitete Bereiche bleiben erhalten, ohne dass Schlagschatten oder überstehende Teile abgeschnitten werden. |
| Gemalte Maske | `mask` | Schwarz (`0`) übernimmt die Pixel unverändert aus `images[0]`. Weiß (`255`) erlaubt Änderungen. Grau überblendet die ursprünglichen und bearbeiteten Pixel linear anhand des Alphawerts. |
| Begrenzungsrahmen | `bounding_boxes` | Akzeptiert 1 bis 32 Rahmen mit normierten Koordinaten `[y_min, x_min, y_max, x_max]`. Die Textanweisung verweist auf diese Rahmen, um Objekte zu platzieren, beizubehalten, zu verschieben, zu skalieren, zu ersetzen oder zu entfernen. |

Bei der Bearbeitung eines vorhandenen Bilds mit `bounding_boxes` geben Anfragen `from`, `src_bbox` und `tgt_bbox` an, um Objekte an ihrer Position zu halten, zu verschieben, zu ersetzen oder zu entfernen. Wird `tgt_bbox` auf `null` gesetzt, entfernt das Modell das Objekt und füllt den Bereich mit Hintergrund aus.[6]

## Modi und API-Preise von FLUX 3.1 Image

FLUX 3.1 Image bietet zwei Modi mit demselben Funktionsumfang. Fast ist für Arbeitsabläufe mit hohem Bildaufkommen ausgelegt, Quality für Typografie, feine Details und konsistente Ergebnisse bei mehreren Referenzbildern.[1][2] Stand 4. Dezember 2026 nennt Black Forest Labs feste Preise pro Bild, gestaffelt nach Modus und Auflösung. Referenzbilder sind im Preis enthalten. Bis zum 17. Dezember 2026 gilt ein Aktionsrabatt von 50 %.[2]

| Auflösungsstufe | Fast: Standardpreis (Aktionspreis bis 17. Dez.) | Quality: Standardpreis (Aktionspreis bis 17. Dez.) |
| --- | --- | --- |
| 1K | 0,015 US-Dollar (0,0075 US-Dollar) | 0,030 US-Dollar (0,015 US-Dollar) |
| 1,5K | 0,024 US-Dollar (0,012 US-Dollar) | 0,042 US-Dollar (0,021 US-Dollar) |
| 2K | 0,040 US-Dollar (0,020 US-Dollar) | 0,060 US-Dollar (0,030 US-Dollar) |
| 2,5K | 0,066 US-Dollar (0,033 US-Dollar) | 0,130 US-Dollar (0,065 US-Dollar) |
| 3,5K | 0,089 US-Dollar (0,0445 US-Dollar) | 0,203 US-Dollar (0,1015 US-Dollar) |
| 4K | 0,110 US-Dollar (0,055 US-Dollar) | 0,280 US-Dollar (0,140 US-Dollar) |

Die BFL-API (`POST https://api.bfl.ai/v1/flux-3.1-image`) verarbeitet Anfragen asynchron. Clients fragen die zurückgegebene `polling_url` wiederholt ab, bis der Status `Ready` lautet. Anschließend laden sie das Ergebnis über die signierte URL in `result.sample` herunter, die nach einer Stunde abläuft.[3][5]

## FLUX 3.1 Image bei Drittanbietern und offene Fragen

Neben dem Image Studio und der direkten API von Black Forest Labs ist FLUX 3.1 Image über API-Gateways von Drittanbietern verfügbar. Die angebotenen Modi und Preise variieren je nach Anbieter.[1][7][8] Stand 4. Dezember 2026 bietet OpenRouter `black-forest-labs/flux-3-1-image` in den Modi `low` (Fast) und `high` (Quality, Standardeinstellung) ab 0,0075 US-Dollar pro Bild an. Vercel AI Gateway führt `bfl/flux-3.1-image` im Modus Quality zu 0,01 US-Dollar pro Bild.[7][8]

Black Forest Labs gibt außerdem an, dass Unternehmenskunden FLUX-Modellgewichte für die Feinabstimmung (Fine-Tuning) und den Betrieb auf eigener Infrastruktur lizenzieren können.[1] Stand 4. Dezember 2026 ist öffentlich nicht dokumentiert, welche Latenzen unabhängige Benchmarks im praktischen Betrieb bei verschiedenen Anbietern und unter unterschiedlichen Warteschlangenbedingungen messen, ob unabhängige Prüfungen den unveränderten Erhalt der Pixel außerhalb der Maske bestätigen und welche Vertragsbedingungen für Lizenzen zur Nutzung der Modellgewichte auf eigener Infrastruktur gelten.[1][4]

## Häufig gestellte Fragen

### Was ist FLUX 3.1 Image?

FLUX 3.1 Image ist ein Modell zur textgesteuerten Bilderzeugung und Bildbearbeitung, das Black Forest Labs am 3. Dezember 2026 veröffentlicht hat. Es unterstützt Auflösungen bis 4K, bis zu 10 Referenzbilder, gemalte Masken und Begrenzungsrahmen. [1][3]

### Wie unterscheiden sich die Modi Fast und Quality bei FLUX 3.1 Image?

Beide Modi bieten dieselben Funktionen zur Bilderzeugung und Bildbearbeitung. Fast ist für ein hohes Bildaufkommen ausgelegt und kostet bei 1K regulär 0,015 US-Dollar pro Bild. Quality ist auf Typografie, feine Details und konsistente Ergebnisse bei mehreren Referenzbildern ausgelegt und kostet bei 1K regulär 0,030 US-Dollar pro Bild. [1][2]

### Wie funktioniert die maskenbasierte Bildbearbeitung mit FLUX 3.1 Image?

Entwickler übergeben eine Schwarz-Weiß-Maske mit demselben Seitenverhältnis wie das erste Eingabebild. An schwarzen Stellen der Maske (0) bleiben die Originalpixel unverändert. An weißen Stellen (255) sind Änderungen möglich. Bei Grauwerten werden die ursprünglichen und bearbeiteten Pixel linear überblendet. [4]

### Wie viele Begrenzungsrahmen und Referenzbilder akzeptiert FLUX 3.1 Image?

Laut der Dokumentation von Black Forest Labs akzeptiert FLUX 3.1 Image pro Anfrage bis zu 10 Referenzbilder und 1 bis 32 strukturierte Begrenzungsrahmen. [3][6]

## Zitierfähige Sätze

- Black Forest Labs kündigte FLUX 3.1 Image am 3. Dezember 2026 über Image Studio und die BFL-API an. [1]
- FLUX 3.1 Image unterstützt sechs Ausgabeauflösungsstufen von 1K (1 MP) bis 4K (16 MP) und akzeptiert bis zu 10 Referenzbilder. [2][3][7]
- Bei der Bearbeitung mit gemalten Masken in FLUX 3.1 Image übernimmt Schwarz (0) die Pixel unverändert aus images[0]. Weiß (255) erlaubt Änderungen, und Grau überblendet die ursprünglichen und bearbeiteten Pixel linear anhand des Alphawerts. [4]
- FLUX 3.1 Image unterstützt 1 bis 32 strukturierte Einträge in bounding_boxes, um Objekte im Bild zu platzieren und zu bearbeiten. [6]
- Stand 4. Dezember 2026 nennt Black Forest Labs für die API bei 1K Standardpreise von 0,015 US-Dollar pro Bild im Modus Fast und 0,030 US-Dollar im Modus Quality. Bis zum 17. Dezember 2026 gilt ein Rabatt von 50 %. [1][2]

## Zeitleiste

- 2026-12-03: Black Forest Labs kündigt FLUX 3.1 Image in Image Studio und der BFL-API an. OpenRouter nimmt das Modell in sein Angebot auf. [1][7]
- 2026-12-04: Black Forest Labs nennt einen API-Aktionsrabatt von 50 % bis zum 17. Dezember 2026 sowie die Verfügbarkeit über OpenRouter und Vercel AI Gateway. [2][7][8]

## Quellen

1. Introducing FLUX 3.1 Image | Black Forest Labs. Black Forest Labs. veröffentlicht 2026-12-03. https://bfl.ai/blog/flux-3-1 (geprüft 2026-12-04; tier 3: official site)
2. Pricing | Black Forest Labs. Black Forest Labs. https://bfl.ai/pricing (geprüft 2026-12-04; tier 3: official site)
3. FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_overview (geprüft 2026-12-04; tier 3: official site)
4. Edit and control with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_edit (geprüft 2026-12-04; tier 3: official site)
5. Generate an image with FLUX 3.1 - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/api-reference/utility/generate-an-image-with-flux-3-1 (geprüft 2026-12-04; tier 3: official site)
6. Bounding boxes with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_bounding_boxes (geprüft 2026-12-04; tier 3: official site)
7. FLUX 3.1 Image - Image Generation API Pricing | OpenRouter. OpenRouter. https://openrouter.ai/black-forest-labs/flux-3-1-image (geprüft 2026-12-04; tier 3: official site)
8. FLUX 3.1 Image API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/bfl/flux-3.1-image (geprüft 2026-12-04; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "FLUX 3.1 Image." Version 526be303, 2026-12-04. https://mimirwiki.com/de/wiki/flux-3-1-image
