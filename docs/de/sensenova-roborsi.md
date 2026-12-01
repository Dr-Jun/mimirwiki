---
title: "SenseNova RoboRSI"
subtitle: "Robotik-Framework für verkörperte KI und offenes Modell mit 27 Milliarden Parametern von SenseTime, das VLA-Steuerungsstrategien mit Code-as-Policy verbindet"
canonical_url: https://mimirwiki.com/de/wiki/sensenova-roborsi
language: de
page_class: entity
revision_sha256: 8b2ae4cc73659311ff8981bea9aded0999f7edf5abbee2cfe30fe33b15e9e525
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/de/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/de/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/de/wiki/sensenova-roborsi.jsonld
translations:
  en: https://mimirwiki.com/wiki/sensenova-roborsi
  ko: https://mimirwiki.com/ko/wiki/sensenova-roborsi
  ja: https://mimirwiki.com/ja/wiki/sensenova-roborsi
  zh: https://mimirwiki.com/zh/wiki/sensenova-roborsi
  es: https://mimirwiki.com/es/wiki/sensenova-roborsi
  fr: https://mimirwiki.com/fr/wiki/sensenova-roborsi
  pt: https://mimirwiki.com/pt/wiki/sensenova-roborsi
  ru: https://mimirwiki.com/ru/wiki/sensenova-roborsi
  it: https://mimirwiki.com/it/wiki/sensenova-roborsi
  hi: https://mimirwiki.com/hi/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# SenseNova RoboRSI

> SenseNova RoboRSI ist ein im November 2026 veröffentlichtes offenes Framework für verkörperte KI von SenseTime. Sein Modell SenseNova-RoboRSI-27B mit 27 Milliarden Parametern kombiniert Vision-Language-Action-Steuerungsstrategien (VLA) mit direkter Robotersteuerung durch Code (Code-as-Policy). SenseTime meldete 34,7 Punkte im Simulationsbenchmark RoboDojo gegenüber 10,0 Punkten für die Vorschauversion. Bei Versuchen mit realen Roboterarmen gelangen 9 von 10 Stapelversuchen mit Piper X und 6 von 10 Greif- und Ablageversuchen mit Piper.

SenseNova RoboRSI ist ein Framework für verkörperte KI mit einem offenen Modell mit 27 Milliarden Parametern (`SenseNova-RoboRSI-27B`). Das SenseNova-Team von SenseTime veröffentlichte es Ende November 2026 zur Entwicklung, Bewertung und rekursiven Verbesserung von Agenten für die robotische Manipulation. Während die frühere Vorschauversion vor allem auf vordefinierte Vision-Language-Action-Fertigkeiten (VLA) zurückgriff, verbindet die Vollversion die Ausführung von VLA-Steuerungsstrategien mit direkter Steuerung durch Code (Code-as-Policy) über einen einheitlichen Werkzeugsatz. So kann das Modell vorgeschlagene Bewegungen prüfen, einzelne Bewegungsabschnitte ausführen oder anhand von Rückmeldungen Code zur Positionierung von Greifern schreiben. SenseTime meldete für den Simulationsbenchmark RoboDojo durchschnittlich 34,7 Punkte und berichtete über Versuche mit realen Roboterarmen der Typen Piper und Piper X.

**Auch bekannt als:** SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## Wichtige Fakten

- **Entwickler:** SenseTime (OpenSenseNova / SenseNova-Team) [2]
- **Modellgröße und Veröffentlichung:** SenseNova-RoboRSI-27B, Vollversion (25. bis 27. November 2026) (Stand 2026-11-30) [1]
- **Steuerungsarchitektur:** Integration von VLA und Code-as-Policy durch gemeinsame Weiterentwicklung von Modell und Ausführungsumgebung [1]
- **Simulationsbenchmark RoboDojo:** Durchschnittlich 34,7 Punkte (das 3,47-Fache der 10,0 Punkte der Vorschauversion, laut Entwickler) (Stand 2026-11-26) [2]
- **Versuche mit realen Robotern:** 9 von 10 Versuchen beim Stapeln von Blöcken (Piper X), 6 von 10 beim Greifen und Ablegen (Piper) (Stand 2026-11-26) [2]

## Grunddaten

- **Entwickler:** SenseTime (SenseNova) [2]
- **Veröffentlichtes Modell:** SenseNova-RoboRSI-27B [5]
- **Veröffentlichungstermine:** 25. November 2026 (Blog), 26. November 2026 (Mitteilung), 27. November 2026 (Hugging Face) [1]
- **Grundprinzip:** VLA und Code-as-Policy mit einheitlichem Werkzeugsatz [1]
- **Simulationsbenchmark:** RoboDojo (Benchmark für Manipulation mit zwei Roboterarmen) [6]
- **Öffentliche Repositorien:** GitHub (OpenSenseNova) und Hugging Face (sensenova) [3]

## Architektur von SenseNova RoboRSI mit VLA und Code-as-Policy

Das SenseNova-Team von SenseTime beschreibt SenseNova RoboRSI als einheitliches Framework, das auf der gemeinsamen Weiterentwicklung von Modell und Ausführungsumgebung beruht und dazu dient, verkörperte Agenten zu entwickeln, zu bewerten und rekursiv zu verbessern.[1][3][4] In der früheren Version `SenseNova-RoboRSI-27B-Preview` stellten die Entwickler aufgabenspezifische Fertigkeiten bereit. Um den Roboter zu bewegen, rief das Modell vor allem vordefinierte Vision-Language-Action-Steuerungsstrategien (VLA) auf.[1][2]

Mit der am 25. und 26. November 2026 angekündigten Vollversion `SenseNova-RoboRSI-27B` stellte SenseTime für alle Aufgaben denselben Werkzeugsatz bereit. Damit kann das Modell mit 27 Milliarden Parametern selbst entscheiden, wann es eine VLA-Steuerungsstrategie aufruft, eine von ihr vorgeschlagene Bewegung prüft, nur einen Teil einer Trajektorie ausführt oder direkt Code schreibt, um einen Robotergreifer zu positionieren und die nächsten Aktionen anhand der Rückmeldungen aus der Ausführung zu koordinieren.[1][2][4]

## RoboDojo-Simulationsbenchmark und Versuche mit realen Robotern

Die Dokumentation und die Ankündigungen zu SenseNova RoboRSI unterscheiden zwischen **Bewertung in der Simulation** und **Versuchen mit realen Robotern**. Beide verwenden unterschiedliche Aufgaben, Hardware und Erfolgskriterien.[2][5][6]

- **Simulationsbenchmark (RoboDojo)**: RoboDojo bewertet die robotische Manipulation mit zwei Armen anhand von Aufgaben zur Interaktion mit Objekten, zum räumlichen Schlussfolgern, zur Gedächtnisleistung und zur Ausführung längerer Handlungsfolgen.[6] Laut SenseTime erzielte `SenseNova-RoboRSI-27B` in RoboDojo durchschnittlich **34,7 Punkte**. Das entspricht dem 3,47-Fachen der 10,0 Punkte der Vorschauversion und liegt über dem Ergebnis, das das RoboDojo-Team für GPT-6-Astra ermittelte.[2]
- **Versuche mit realen Robotern (Transfer von der Simulation auf reale Hardware)**: Laut SenseTime stapelte die Vollversion mit in der Simulation trainierten Modellgewichten in **9 von 10 Versuchen** Blöcke mit einem **Piper X**-Roboterarm. Mit einem **Piper**-Roboterarm griff sie in **6 von 10 Versuchen** verschiedene Gegenstände und legte sie wieder ab.[2]

## Open-Source-Repositorien und Modellkarte von SenseNova RoboRSI

SenseTime veröffentlichte das Framework SenseNova RoboRSI, die Benchmark-Integration und die Modellgewichte in öffentlichen Repositorien auf GitHub und Hugging Face.[3][4][5][6] Das GitHub-Repository `OpenSenseNova/SenseNova-RoboRSI` enthält die technische Beschreibung (`docs/sensenova-roborsi-27b.md`) und die Integration zur Bewertung mit RoboDojo (`benchmarks/robodojo/README.md`). Auf Hugging Face finden sich die am 27. November 2026 aktualisierte Modellkarte für `sensenova/SenseNova-RoboRSI-27B` und der technische Beitrag im Community-Blog vom 25. November 2026.[1][3][4][5][6]

## Quellenlage und unbestätigte Angaben zu SenseNova RoboRSI

Die Leistungswerte, die Anzahl der Aufgaben und die Architekturdetails in diesem Artikel zu SenseNova RoboRSI stammen ausschließlich aus der offiziellen Mitteilung von SenseTime, der Modellkarte und dem Blogbeitrag auf Hugging Face sowie der GitHub-Dokumentation. Diese Quellen wurden am 30. November 2026 überprüft.[1][2][3][4][5][6] Ob unabhängige Dritte die Ergebnisse mit anderer Roboterhardware oder in anderen Umgebungen reproduzieren können und wie zuverlässig das System im Langzeitbetrieb ist, bleibt unbestätigt.[2]

## Häufig gestellte Fragen

### Was ist SenseNova RoboRSI?

SenseNova RoboRSI ist ein Open-Source-Framework für verkörperte KI von SenseTime mit einem Modell mit 27 Milliarden Parametern (SenseNova-RoboRSI-27B). Für die robotische Manipulation kombiniert es Vision-Language-Action-Steuerungsstrategien (VLA) mit direkter Steuerung durch Code (Code-as-Policy). [1][2][3]

### Wie unterscheiden sich der Simulationsbenchmark und die Versuche mit realen Robotern bei SenseNova RoboRSI?

Für den Simulationsbenchmark RoboDojo zur Manipulation mit zwei Armen meldete SenseTime durchschnittlich 34,7 Punkte gegenüber 10,0 Punkten für die Vorschauversion. Auf realer Hardware mit in der Simulation trainierten Modellgewichten meldete SenseTime 9 von 10 erfolgreichen Stapelversuchen mit einem Piper X und 6 von 10 erfolgreichen Greif- und Ablageversuchen mit einem Piper. [2][6]

### Was änderte sich mit der Vollversion gegenüber SenseNova-RoboRSI-27B-Preview?

Die Vorschauversion nutzte vor allem vordefinierte, aufgabenspezifische VLA-Fertigkeiten. Die Vollversion stellt für alle Aufgaben einen einheitlichen Werkzeugsatz bereit. Das Modell kann damit selbst entscheiden, ob es eine VLA-Steuerungsstrategie aufruft, einen Teil einer Bewegung ausführt oder direkt Steuerungscode schreibt. [1][2]

### Wo sind die Modellgewichte und der Benchmark-Code von SenseNova RoboRSI verfügbar?

Das Framework, die technische Dokumentation und die RoboDojo-Integration liegen auf GitHub unter OpenSenseNova/SenseNova-RoboRSI. Die Gewichte des Modells mit 27 Milliarden Parametern sind auf Hugging Face unter sensenova/SenseNova-RoboRSI-27B verfügbar. [3][5][6]

## Zitierfähige Sätze

- SenseNova-RoboRSI-27B ist ein Modell für verkörperte KI von SenseTime mit 27 Milliarden Parametern, das Vision-Language-Action-Steuerungsstrategien (VLA) mit direkter Steuerung durch Code (Code-as-Policy) kombiniert. [1][2]
- Laut SenseTime erzielte SenseNova-RoboRSI-27B im Simulationsbenchmark RoboDojo durchschnittlich 34,7 Punkte. Das entspricht dem 3,47-Fachen der 10,0 Punkte der Vorschauversion. [2]
- Bei Transferversuchen mit realen Robotern und in der Simulation trainierten Modellgewichten meldete SenseTime 9 von 10 erfolgreichen Versuchen beim Stapeln von Blöcken mit einem Piper X und 6 von 10 erfolgreichen Versuchen beim Greifen und Ablegen mit einem Piper. [2]
- RoboDojo bewertet die robotische Manipulation mit zwei Armen anhand von Aufgaben zur Interaktion mit Objekten, zum räumlichen Schlussfolgern, zur Gedächtnisleistung und zur Ausführung längerer Handlungsfolgen. [6]

## Zeitleiste

- 2026-11-25: SenseNova veröffentlicht auf Hugging Face einen technischen Blogbeitrag darüber, wie Modell und Ausführungsumgebung gemeinsam weiterentwickelt werden, um VLA und Code-as-Policy zu integrieren. [1]
- 2026-11-26: SenseTime kündigt die Vollversion von SenseNova-RoboRSI-27B an und meldet 34,7 Punkte in RoboDojo sowie Versuche mit realen Roboterarmen der Typen Piper und Piper X. [2]
- 2026-11-27: Das Modellrepository sensenova/SenseNova-RoboRSI-27B auf Hugging Face wird zusammen mit der Benchmark-Dokumentation auf GitHub aktualisiert. [3][5]

## Quellen

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). veröffentlicht 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (geprüft 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. veröffentlicht 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (geprüft 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (geprüft 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (geprüft 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). veröffentlicht 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (geprüft 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (geprüft 2026-11-30; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "SenseNova RoboRSI." Version 8b2ae4cc, 2026-11-30. https://mimirwiki.com/de/wiki/sensenova-roborsi
