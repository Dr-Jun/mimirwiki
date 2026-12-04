---
title: "Molmo 3"
subtitle: "Quelloffene Familie von Bild-Sprach-Modellen des Allen Institute for AI, die visuelle Verankerung in 2D und 3D mit räumlichem Schlussfolgern verbindet"
canonical_url: https://mimirwiki.com/de/wiki/molmo-3
language: de
page_class: entity
revision_sha256: a3ba087bc4db68e27d021ba4ce21d0fe3697fa6598ffdaa038a52d717915ff35
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/molmo-3.md
  txt: https://mimirwiki.com/de/wiki/molmo-3.txt
  json: https://mimirwiki.com/de/wiki/molmo-3.json
  jsonld: https://mimirwiki.com/de/wiki/molmo-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmo-3
  ko: https://mimirwiki.com/ko/wiki/molmo-3
  ja: https://mimirwiki.com/ja/wiki/molmo-3
  zh: https://mimirwiki.com/zh/wiki/molmo-3
  es: https://mimirwiki.com/es/wiki/molmo-3
  fr: https://mimirwiki.com/fr/wiki/molmo-3
  pt: https://mimirwiki.com/pt/wiki/molmo-3
  ru: https://mimirwiki.com/ru/wiki/molmo-3
  it: https://mimirwiki.com/it/wiki/molmo-3
  hi: https://mimirwiki.com/hi/wiki/molmo-3
  ar: https://mimirwiki.com/ar/wiki/molmo-3
---

# Molmo 3

> Molmo 3 ist eine offene Familie von Bild-Sprach-Modellen mit 4 bzw. 8 Milliarden Parametern, die das Allen Institute for AI (Ai2) am 3. Dezember 2026 unter Apache 2.0 veröffentlichte. Neben allgemeinem Bild- und Videoverständnis bietet sie spezialisierte Ausgabeköpfe für Punktlokalisierung und Segmentierung und unterstützt visuelle Verankerung in 2D und 3D, die Schätzung metrischer Tiefe und von Oberflächennormalen, Punktverfolgung in Videos sowie räumliches Schlussfolgern.

Molmo 3 ist eine Familie offener Bild-Sprach-Modelle (Vision-Language Models, VLMs), die das Allen Institute for AI (Ai2) am 3. Dezember 2026 unter der Apache-2.0-Lizenz veröffentlichte. Die Modelle verbinden das Verständnis dreidimensionaler Szenengeometrie, die visuelle Verankerung in 2D und 3D sowie räumliches und handlungsbezogenes Schlussfolgern in einer physischen Umgebung (Embodied Reasoning) mit allgemeinem Bild- und Videoverständnis. Die beiden Varianten mit 4 bzw. 8 Milliarden Parametern (`Molmo3-4B` und `Molmo3-8B`) kombinieren ein vortrainiertes Sprachmodell und einen Bildencoder mit spezialisierten Ausgabeköpfen für Punktlokalisierung und Segmentierung. Sie geben Koordinaten, metrische Tiefenwerte, Oberflächennormalen, Segmentierungsmasken und 3D-Begrenzungsrahmen als strukturierte JSON-Daten aus. Molmo 3 erschien als vierter und letzter Teil des offenen Forschungspakets Beyond the Model von Ai2.

**Auch bekannt als:** Molmo3, Molmo3-4B, Molmo3-8B

## Wichtige Fakten

- **Entwickler:** Allen Institute for AI (Ai2) [1]
- **Veröffentlichungsdatum:** 2026-12-03 [1]
- **Modellgrößen:** Molmo3-4B und Molmo3-8B [4]
- **Lizenz:** Apache 2.0 [5]
- **Hauptsprache:** Englisch [5]

## Grunddaten

- **Entwickler:** Allen Institute for AI (Ai2) und universitäre Partner [5]
- **Veröffentlichungsdatum:** 2026-12-03 [1]
- **Modellfamilie:** Bild-Sprach-Modell (VLM) [1]
- **Veröffentlichte Modell-Checkpoints:** Molmo3-4B, Molmo3-8B [4]
- **Eingaben:** Text, Einzelbilder, mehrere Bilder, Videos, Punkte, optionale Tiefenkarte [5]
- **Räumlich verankerte Ausgaben:** 2D- und 3D-Punkte, Masken, Tiefe, Normalen, Punkttrajektorien, 3D-Begrenzungsrahmen [5]
- **Sprache:** Englisch [5]
- **Lizenz:** Apache 2.0 [5]
- **Verbreitung:** Hugging Face, GitHub, vLLM, Ollama [5]

## Molmo 3 im Überblick und Umfang der Veröffentlichung

Das Allen Institute for AI (Ai2) kündigte Molmo 3 am 3. Dezember 2026 als letzten Teil seiner vierteiligen offenen Forschungsreihe Beyond the Model an.[1] Forschende von Ai2 entwickelten Molmo 3 gemeinsam mit Partnern der Seoul National University, von Georgia Tech, der University of Washington, der UIUC, des Thinking Machines Lab, der Johns Hopkins University und der UNC Chapel Hill. Molmo 3 verbindet die Wahrnehmung dreidimensionaler Geometrie mit dem allgemeinen Verständnis von Einzelbildern, mehreren Bildern und Videos aus Molmo 2.[3][5]

Ai2 veröffentlichte zwei Modellvarianten unter der Apache-2.0-Lizenz, `allenai/Molmo3-4B` und `allenai/Molmo3-8B`. Zur Veröffentlichung gehörten außerdem ein technischer Bericht, öffentlich zugängliche Modellkonfigurationen, Unterstützung für vLLM und ein Eintrag in der Ollama-Modellbibliothek (`molmo3`).[2][3][4][5][6][7][8]

## Punktlokalisierung, Segmentierung und räumliche 3D-Ausgaben von Molmo 3

Molmo 3 ergänzt ein vortrainiertes Sprachmodell und einen Bildencoder um spezialisierte Ausgabeköpfe für Punktlokalisierung und Segmentierung. Diese wurden in zwei Stufen trainiert, zunächst ausschließlich mit Einzelbildern, anschließend mit Einzelbildern, mehreren Bildern und Videos.[5] `processor.decode` kombiniert generierte XML-Markierungen wie `<points>`, `<points3d>`, `<pointsn>`, `<tracks>`, `<seg>` und `<box3d>` mit den Ergebnissen der Ausgabeköpfe. Dadurch stehen Koordinaten und Konfidenzwerte als strukturierte JSON-Daten zur Verfügung, statt dass Rohkoordinaten nur im Fließtext ausgegeben werden.[5]

| Typ der visuellen Verankerung (`type`) | Strukturierte Ausgabefelder |
| --- | --- |
| `points` | Bildindex (`mm_ix`), Pixelkoordinaten `x`, `y` und normalisierte Koordinaten `x_norm`, `y_norm` |
| `points_3d` | `mm_ix`, `x`, `y` und metrische Tiefe (`depth`) in Metern |
| `points_normal` | `mm_ix`, `x`, `y` und Oberflächennormale im Kamerakoordinatensystem (`nx`, `ny`, `nz`) |
| `segmentation` | Masken im COCO-RLE-Format (`masks`) und Bildindizes (`mm_ids`) |
| `bounding_boxes_3d` | `center_2d`, `depth`, `size`, `rotation` und 3D-Mittelpunkt (`center`) im Kamerakoordinatensystem |
| `video_points` / `video_tracks` | Zeitstempel `time` (in Sekunden), `object_id`, `x`, `y` |
| `camera_intrinsics` | Horizontaler und vertikaler Bildwinkel (`hfov`, `vfov`) in Grad |

Molmo 3 akzeptiert über `processor.encode_document` auch visuell verankerte Punkte als Eingabe. Damit lassen sich gezielte räumliche Anfragen stellen, etwa zur Tiefenschätzung an einem vorgegebenen Punkt, zur Markierung von Stellen, die eine Handlung ermöglichen (Affordance Pointing), oder zu schrittweisen Bewegungsanweisungen (`DoPoints`).[5]

## Von Ai2 berichtete Evaluationsergebnisse zu Molmo 3

In seiner Ankündigung vom 3. Dezember 2026 berichtete Ai2, dass Molmo 3 bei den untersuchten Aufgaben zur Schätzung von Tiefe und Oberflächennormalen an vorgegebenen Punkten besser abschnitt als geschlossene Modelle, darunter Gemini 4 Argon und GPT-6 Astra.[1] Ai2 nannte außerdem Robotik, erweiterte Realität (Augmented Reality) und 3D-Rekonstruktion als Zielbereiche, in denen Objekte im dreidimensionalen Raum lokalisiert und Punkte über verschiedene Kameraperspektiven hinweg verfolgt werden müssen. Dazu zählen auch verdeckte Punkte.[1]

Die Vergleiche beruhen auf den Benchmarks und Aufgabenkonfigurationen von Ai2, die im Blogbeitrag zur Veröffentlichung und im technischen Bericht beschrieben sind.[1][3]

## Einschränkungen und offene Fragen zu Molmo 3

Die Modellkarten von `Molmo3-4B` und `Molmo3-8B` nennen Englisch als unterstützte Sprache. Ihnen zufolge wurde Molmo 3 mit öffentlich verfügbaren Datensätzen Dritter und mehreren neuen Datensätzen von Ai2 trainiert, deren Veröffentlichung geplant ist.[4][5]

Stand 4. Dezember 2026 bleiben unabhängige Wiederholungen der Benchmark-Tests durch Dritte, die Generalisierungsleistung unter realen Bedingungen außerhalb der Evaluationsaufgaben von Ai2 sowie die genauen Veröffentlichungstermine für alle begleitenden Trainingsdatensätze und Code-Artefakte unbestätigt.[1][5]

## Häufig gestellte Fragen

### Was ist Molmo 3?

Molmo 3 ist eine offene Familie von Bild-Sprach-Modellen mit 4 bzw. 8 Milliarden Parametern, die das Allen Institute for AI (Ai2) am 3. Dezember 2026 unter der Apache-2.0-Lizenz veröffentlichte. Sie ist für visuelle Verankerung in 2D und 3D, die Schätzung von Szenengeometrie und räumliches Schlussfolgern ausgelegt. [1][4][5]

### Welche Ausgaben liefern die Ausgabeköpfe von Molmo 3 für Punktlokalisierung und 3D-Schätzung?

Über spezialisierte Ausgabeköpfe für Punktlokalisierung und Segmentierung gibt Molmo 3 strukturierte JSON-Daten aus. Dazu gehören 2D-Punkte in Pixelkoordinaten und normalisierten Koordinaten, metrische Tiefe in Metern, Oberflächennormalenvektoren, Segmentierungsmasken im COCO-RLE-Format, Punkttrajektorien in Videos, Kamerabildwinkel und 3D-Begrenzungsrahmen. [5]

### In welchen Modellgrößen und unter welcher Lizenz ist Molmo 3 verfügbar?

Ai2 veröffentlichte Molmo3-4B und Molmo3-8B unter der Apache-2.0-Lizenz auf Hugging Face. Die Modelle werden von vLLM unterstützt und sind auch über Ollama verfügbar. [4][5][8]

### Kann Molmo 3 Koordinaten sowohl einlesen als auch ausgeben?

Ja. Über `processor.encode_document` lassen sich Punkte in Pixelkoordinaten oder normalisierten Koordinaten übergeben, um Informationen zu bestimmten Stellen abzufragen, etwa die metrische Tiefe an den angegebenen Punkten. [5]

## Zitierfähige Sätze

- Das Allen Institute for AI (Ai2) veröffentlichte Molmo 3 am 3. Dezember 2026 in Varianten mit 4 bzw. 8 Milliarden Parametern unter der Apache-2.0-Lizenz. [1][4][5]
- Molmo 3 verwendet spezialisierte Ausgabeköpfe für Punktlokalisierung und Segmentierung. Es gibt 2D- und 3D-Punkte, metrische Tiefe, Oberflächennormalen, Masken im COCO-RLE-Format, Punkttrajektorien in Videos und 3D-Begrenzungsrahmen als strukturierte JSON-Daten aus. [5]
- Molmo 3 wurde in zwei Stufen trainiert, zunächst ausschließlich mit Einzelbildern, dann mit Einzelbildern, mehreren Bildern und Videos. Das Modell unterstützt Englisch. [5]
- In den von Ai2 berichteten Evaluationen schnitt Molmo 3 bei der Vorhersage von Tiefe und Oberflächennormalen an vorgegebenen Punkten besser ab als Gemini 4 Argon und GPT-6 Astra. [1]
- Molmo 3 ist über Hugging Face, die vLLM-Integration und die Ollama-Modellbibliothek verfügbar. [2][5][8]

## Zeitleiste

- 2026-12-03: Ai2 veröffentlicht Molmo 3 (Molmo3-4B und Molmo3-8B) unter Apache 2.0 als letzten Teil seiner offenen Forschungsreihe Beyond the Model. [1][4][5]

## Quellen

1. Molmo 3: Bringing 3D understanding and grounding to an open vision-language model. Allen Institute for AI (Hugging Face Blog). veröffentlicht 2026-12-03. https://huggingface.co/blog/allenai/molmo3 (geprüft 2026-12-04; tier 3: official site)
2. allenai/Molmo3-8B at main. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/tree/main (geprüft 2026-12-04; tier 3: official site)
3. Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model. Allen Institute for AI. veröffentlicht 2026-12. https://allenai.org/papers/molmo3 (geprüft 2026-12-04; tier 3: official site)
4. allenai/Molmo3-4B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-4B/raw/main/README.md (geprüft 2026-12-04; tier 3: official site)
5. allenai/Molmo3-8B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/README.md (geprüft 2026-12-04; tier 3: official site)
6. allenai/Molmo3-8B config.json. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/config.json (geprüft 2026-12-04; tier 3: official site)
7. Molmo | Ai2. Allen Institute for AI. https://allenai.org/molmo (geprüft 2026-12-04; tier 3: official site)
8. molmo3 - Ollama Library. Ollama. https://ollama.com/library/molmo3 (geprüft 2026-12-04; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Molmo 3." Version a3ba087b, 2026-12-04. https://mimirwiki.com/de/wiki/molmo-3
