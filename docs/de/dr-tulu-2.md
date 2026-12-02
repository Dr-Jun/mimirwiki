---
title: "DR Tulu 2"
subtitle: "Offener Deep-Research-Agent mit 4 Milliarden Parametern vom Allen Institute for AI, trainiert in simulierten Suchumgebungen"
canonical_url: https://mimirwiki.com/de/wiki/dr-tulu-2
language: de
page_class: entity
revision_sha256: 0d11c39083b1fe28efff29b575cefd0b621d359704e8b2c3a74cd9a301d51417
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/dr-tulu-2.md
  txt: https://mimirwiki.com/de/wiki/dr-tulu-2.txt
  json: https://mimirwiki.com/de/wiki/dr-tulu-2.json
  jsonld: https://mimirwiki.com/de/wiki/dr-tulu-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/dr-tulu-2
  ko: https://mimirwiki.com/ko/wiki/dr-tulu-2
  ja: https://mimirwiki.com/ja/wiki/dr-tulu-2
  zh: https://mimirwiki.com/zh/wiki/dr-tulu-2
  es: https://mimirwiki.com/es/wiki/dr-tulu-2
  fr: https://mimirwiki.com/fr/wiki/dr-tulu-2
  pt: https://mimirwiki.com/pt/wiki/dr-tulu-2
  ru: https://mimirwiki.com/ru/wiki/dr-tulu-2
  it: https://mimirwiki.com/it/wiki/dr-tulu-2
  hi: https://mimirwiki.com/hi/wiki/dr-tulu-2
  ar: https://mimirwiki.com/ar/wiki/dr-tulu-2
---

# DR Tulu 2

> DR Tulu 2 wurde am 1. Dezember 2026 angekündigt und kombiniert das 4-Milliarden-Parameter-Modell DR-Tulu2-4B (direkt ausgehend von Qwen3.5-4B per Reinforcement Learning ohne überwachtes Fine-Tuning oder Destillation nachtrainiert) mit DR-Anything, einem separaten Framework zum Erstellen lokaler simulierter Suchumgebungen. Ai2 veröffentlichte die Gewichte unter Apache 2.0, Trainings- und Evaluationscode auf GitHub, einen technischen Bericht sowie drei Fachdatensätze unter ODC-By (allgemeines Web, Wissenschaft und Finanzen). Ai2 meldete Bestwerte unter den verglichenen offenen DR-Agenten in 9 von 10 Benchmarks sowie keine beobachtete Sim-to-Real-Lücke.

DR Tulu 2 (veröffentlicht als Modell DR-Tulu2-4B) ist ein offener Deep-Research-Agent (DR-Agent), der vom Allen Institute for AI (Ai2) und akademischen Partnern entwickelt wurde, um mehrstufige Suche, Lektüre und Synthese über Web- und Fachkorpora hinweg durchzuführen.

**Auch bekannt als:** DR-Tulu2-4B, DR-Anything, Ai2 DR Tulu 2

## Wichtige Fakten

- **Entwickler:** Allen Institute for AI (Ai2) und universitäre Partner [4]
- **Veröffentlichungsdatum:** 1. Dezember 2026 [1]
- **Basismodell und Größe:** Qwen3.5-4B (4B dichte Parameter, 128K Kontext) [4]
- **Trainingsmethode:** Direktes RL in simulierten Umgebungen über DR-Anything [1]
- **Modelllizenz:** Apache 2.0 (Datensätze separat unter ODC-By) [4]

## Grunddaten

- **Projektname:** DR Tulu 2 (Modell: DR-Tulu2-4B) [1]
- **Framework:** DR-Anything (Generator für simulierte Suchumgebungen) [1]
- **Entwickler:** Ai2, UW, University of Waterloo, CMU [4]
- **Veröffentlichungsdatum:** 1. Dezember 2026 [1]
- **Basismodell:** Qwen3.5-4B [4]
- **Parameter:** 4 Milliarden (dicht) [4]
- **Trainings-Rollout:** 128K-Token-Kontext; bis zu 150 Tool-Aufrufe pro Rollout [4]
- **Veröffentlichte Domänen:** Allgemeines Web, wissenschaftliche Literatur, Finanzberichte [1]
- **Modelllizenz:** Apache 2.0 [4]
- **Datensatzlizenz:** ODC-By (Web-, Wissenschafts- und Finanzkorpora) [5]

## DR Tulu 2 im Überblick und Veröffentlichung im Dezember 2026

DR Tulu 2 wurde am 1. Dezember 2026 vom Allen Institute for AI (Ai2) gemeinsam mit Forschenden der University of Washington, der University of Waterloo und der Carnegie Mellon University als zweite von vier offenen Veröffentlichungen im Rahmen des Ai2-Events Beyond the Model vorgestellt. Die Veröffentlichung umfasst das 4-Milliarden-Parameter-Agentenmodell DR-Tulu2-4B, das Framework DR-Anything zur Umgebungsgenerierung, offenen Evaluations- und Trainingscode, einen technischen Bericht sowie drei domänenspezifische Suchumgebungen.[1][4]

Ai2 trennt das Agentenmodell vom Umgebungs-Framework: DR-Tulu2-4B ist das Modell, das über mehrere Züge hinweg iterativ Suchanfragen stellt, Seiten öffnet und Antworten synthetisiert, während DR-Anything das separate Framework ist, mit dem Forschungsfragen, Verifizierer und lokale Dokumentkorpora für das Training synthetisiert werden.[1][2]

## DR Tulu 2, DR-Anything und simuliertes Reinforcement Learning

Das Training von Deep-Research-Agenten mit Reinforcement Learning (RL) gegen kommerzielle Live-Websuch-APIs wird durch Gebühren pro Anfrage, Ratenbegrenzungen und Netzwerklatenz eingeschränkt. DR-Anything behebt diesen Engpass, indem es auf Basis einer Dokumentensammlung und einiger Seed-Fragen fundierte Forschungsfragen und Bewertungs-Verifizierer synthetisiert sowie einen lokalen durchsuchbaren Korpus (bereitgestellt über lokale BM25-Indizes) um Webseiten erweitert, die ein Agent voraussichtlich abfragt.[1][2][3]

DR-Tulu2-4B wird per Reinforcement Learning direkt auf Basis von Qwen3.5-4B nachtrainiert, ohne überwachtes Fine-Tuning (SFT) und ohne Destillation aus einem größeren Lehrermodell. Laut der Hugging-Face-Modellkarte wird das dichte 4B-Modell mit einem Kontextfenster von 128K Tokens und bis zu 150 Tool-Aufrufen pro Rollout trainiert und interagiert dabei mit lokalen Such- und Web-Terminal-Tools.[4]

## Berichtete Benchmarks und Trainingseffizienz von DR Tulu 2

In seinem technischen Bericht und im Ankündigungsbeitrag meldete Ai2, dass DR-Tulu2-4B unter den verglichenen offenen Deep-Research-Agenten in 9 von 10 Benchmarks aus den Bereichen allgemeines Web, Finanzen und wissenschaftliche Forschung Bestwerte erreichte. Laut Ai2 übertraf DR-Tulu2-4B die stärkste evaluierte offene Baseline (Tongyi DeepResearch mit Seitenzusammenfasser) über alle zehn Benchmarks hinweg im Schnitt um 9,7 Punkte und lag im Durchschnitt mehr als 8 Punkte vor einem Agenten auf Basis des deutlich größeren Nemotron 3 Super 120B-A12B.[1][2]

In Abbildung 4(a) des technischen Berichts verglich Ai2 Live-Web-Training und simuliertes Training über drei Aufgaben bei 200 Trainingsschritten und berichtete eine durchschnittliche Genauigkeit von 38,2 für das simulierte Training gegenüber 35,4 für das Live-Web-Training, was darauf hindeutet, dass in diesen Experimenten keine Sim-to-Real-Lücke beobachtet wurde. Die Autoren gaben außerdem eine 233-mal schnellere Suchwartezeit pro Rollout (0,8 Sekunden gegenüber 186 Sekunden) und 260-mal geringere experimentelle Suchkosten (17,52 USD gegenüber 4.548 USD) durch die Verlagerung der Suche in den Offline-Betrieb an.[2]

## Offene Artefakte, Lizenzen und ungeprüfte Grenzen von DR Tulu 2

Ai2 veröffentlichte die Gewichte von DR-Tulu2-4B auf Hugging Face sowie seine Prime-RL-Trainingsrezepte, den Verifiers-Evaluationsclient und den lokalen BM25-Index-Builder auf GitHub unter der Apache-2.0-Lizenz, vorbehaltlich der Responsible Use Guidelines von Ai2 für Forschung und Lehre. Die drei begleitenden Fachdatensätze auf Hugging Face (allenai/dr-tulu2-web, allenai/dr-tulu2-science und allenai/dr-tulu2-finance) werden separat unter der ODC-By-Lizenz vertrieben.[3][4][5][6][7]

Mit Stand 2. Dezember 2026 stammen sämtliche Genauigkeits- und Kostenangaben aus Ai2s eigenem technischen Bericht und dem kontrollierten Versuchsaufbau. Unabhängige Replikationen durch Dritte, die Generalisierung auf nicht-englische Sprachen oder ungesehene Dokumentverteilungen sowie laufende Produktionskosten im Vollbetrieb (im Unterschied zu experimentellen Such-API-Gebühren) sind bislang nicht überprüft.[2]

## Häufig gestellte Fragen

### Worin besteht der Unterschied zwischen DR Tulu 2 und DR-Anything?

DR Tulu 2 (veröffentlicht als DR-Tulu2-4B) ist das 4-Milliarden-Parameter-Modell des Deep-Research-Agenten, das sucht und Antworten synthetisiert. DR-Anything ist das separate Framework, das Ai2 zur automatischen Erzeugung von Trainingsfragen, Verifizierern und lokalen simulierten Suchumgebungen entwickelt hat. [1][2]

### Welches Basismodell und welche Trainingsmethode verwendet DR-Tulu2-4B?

DR-Tulu2-4B wird direkt auf Grundlage von Qwen3.5-4B mittels Reinforcement Learning in simulierten Suchumgebungen nachtrainiert, ohne überwachtes Fine-Tuning (SFT) oder Destillation aus einem Lehrermodell. [4]

### Wie schnitt das simulierte Training in Ai2s Tests im Vergleich zum Training mit Live-Websuche ab?

In Abbildung 4(a) des technischen Berichts von Ai2 erreichte das simulierte Training nach 200 Updates über drei Aufgaben eine durchschnittliche Genauigkeit von 38,2 gegenüber 35,4 beim Live-Web-Training, während die Suchwartezeit um das 233-Fache und die experimentellen Suchkosten von 4.548 USD auf 17,52 USD gesenkt wurden. [2]

### Welche Lizenzen gelten für Gewichte, Code und Datensätze von DR Tulu 2?

Die Modellgewichte von DR-Tulu2-4B und das GitHub-Repository stehen unter der Apache-2.0-Lizenz, während die drei auf Hugging Face veröffentlichten Datensätze (Web, Wissenschaft und Finanzen) unter der ODC-By-Lizenz stehen. [3][4][5][6][7]

## Zitierfähige Sätze

- Ai2 veröffentlichte DR Tulu 2 (DR-Tulu2-4B) und DR-Anything am 1. Dezember 2026 zusammen mit Code, einem technischen Bericht sowie Umgebungen für Web, Wissenschaft und Finanzen. [1][2][3]
- DR-Tulu2-4B wird direkt ausgehend von Qwen3.5-4B per Reinforcement Learning ohne SFT oder Destillation nachtrainiert, mit 128K Kontext und bis zu 150 Tool-Aufrufen pro Rollout. [4][1]
- Ai2 berichtete Bestwerte unter den verglichenen offenen Deep-Research-Agenten in 9 von 10 Benchmarks und einen durchschnittlichen Vorsprung von 9,7 Punkten gegenüber Tongyi DeepResearch. [1][2]
- In Ai2s Vergleich in Abbildung 4(a) nach 200 Updates über drei Aufgaben erzielte das simulierte Training 38,2 gegenüber 35,4 beim Live-Web-Training, bei 233-fach schnellerer und 260-fach günstigerer experimenteller Suche. [2]
- Die Gewichte von DR-Tulu2-4B und der GitHub-Code werden unter Apache 2.0 veröffentlicht, während die Hugging-Face-Datensätze für Web, Wissenschaft und Finanzen unter ODC-By lizenziert sind. [4][3][5][6][7]

## Zeitleiste

- 2026-12-01: Das Allen Institute for AI (Ai2) und universitäre Partner veröffentlichen DR Tulu 2 (DR-Tulu2-4B), DR-Anything, den technischen Bericht, Apache-2.0-Code und -Gewichte sowie drei simulierte Suchdatensätze unter ODC-By. [1][2][3][4]

## Quellen

1. Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments. Allen Institute for AI (Ai2). veröffentlicht 2026-12-01. https://allenai.org/blog/dr-tulu2 (geprüft 2026-12-02; tier 3: official site)
2. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents. Allen Institute for AI (Ai2). veröffentlicht 2026-12-01. https://allenai.org/papers/dr-tulu2 (geprüft 2026-12-02; tier 3: official site)
3. allenai/dr-tulu2 Official Repository. GitHub (Allen Institute for AI). veröffentlicht 2026-12-01. https://github.com/allenai/dr-tulu2 (geprüft 2026-12-02; tier 3: official site)
4. allenai/DR-Tulu2-4B Model Card. Hugging Face. veröffentlicht 2026-12-01. https://huggingface.co/allenai/DR-Tulu2-4B (geprüft 2026-12-02; tier 3: official site)
5. allenai/dr-tulu2-web Dataset Card. Hugging Face. veröffentlicht 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-web (geprüft 2026-12-02; tier 3: official site)
6. allenai/dr-tulu2-science Dataset Card. Hugging Face. veröffentlicht 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-science (geprüft 2026-12-02; tier 3: official site)
7. allenai/dr-tulu2-finance Dataset Card. Hugging Face. veröffentlicht 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-finance (geprüft 2026-12-02; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "DR Tulu 2." Version 0d11c390, 2026-12-02. https://mimirwiki.com/de/wiki/dr-tulu-2
