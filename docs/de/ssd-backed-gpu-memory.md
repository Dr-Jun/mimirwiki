---
title: "SSD-gestützte GPU-Speichererweiterung"
subtitle: "Architektur zur Erweiterung des effektiven GPU-Speicherraums über High-Bandwidth Memory (HBM) hinaus mittels schneller NVMe-SSDs und Software für feingranularen Datenzugriff"
canonical_url: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
language: de
page_class: concept
revision_sha256: c75f6fa7ad0e2fb013745bb90f96f820bc1798633d8ddba9f5a2f79cc1ae9e81
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

# SSD-gestützte GPU-Speichererweiterung

> Die SSD-gestützte GPU-Speichererweiterung vergrößert den effektiven GPU-Speicher über High-Bandwidth Memory (HBM) hinaus, indem GPUs feingranular auf Daten zugreifen, die auf schnellen NVMe-SSDs liegen. Ende November 2026 haben Kioxia und NVIDIA einen Proof-of-Concept mit einem NVIDIA-GB200-NVL72-Rack, 144 SSDs Kioxia XD8 mit je 7,68 TB (rund 1,1 PB Rohkapazität der SSDs) und der Software NVIDIA SCADA demonstriert, die auf 2 Billionen Vektoren ausgerichtet ist.

Die SSD-gestützte GPU-Speichererweiterung ist eine Speicher- und Speicherarchitektur für Rechenzentren. Sie legt große KI-Datensätze auf schnellen NVMe-Solid-State-Drives (SSDs) ab, auf die GPUs direkt zugreifen können. So lässt sich der effektive Speicherraum über die Grenzen des High-Bandwidth Memory (HBM) hinaus erweitern, ohne den HBM zu ersetzen. In regionalen Ankündigungen vom 25. bis 27. November 2026 (Nordamerika, Japan und Europa) haben Kioxia und NVIDIA einen Proof-of-Concept auf Rack-Ebene offengelegt. Dieser nutzt ein NVIDIA-GB200-NVL72-Rack (18 Serverknoten), 144 NVMe-SSDs vom Typ Kioxia XD8 Series mit je 7,68 TB im Formfaktor E1.S, die zusammen rund 1,1 PB Rohspeicherkapazität ergeben, sowie die Software NVIDIA SCADA (Scaled Accelerated Data Access), die einen Zugriff mit 512 Byte unterstützt. Ziel ist eine Datenbank mit 2 Billionen Vektoren.

**Auch bekannt als:** SSD-gestützter GPU-Speicher, SSD 기반 GPU 메모리 확장

## Wichtige Fakten

- **PoC-Rack-Plattform:** NVIDIA GB200 NVL72 (18 Serverknoten) (Stand 2026-11-26) [1]
- **Rohe SSD-Speicherkapazität:** Etwa 1,1 PB (144 x Kioxia XD8 mit je 7,68 TB, E1.S NVMe-SSDs) (Stand 2026-11-26) [1]
- **Softwareschicht und Granularität:** NVIDIA SCADA (Scaled Accelerated Data Access); Zugriff mit 512 Byte (Stand 2026-11-27) [5]
- **Vom Hersteller angegebene Zielgröße:** Mögliche Verarbeitung einer Datenbank mit 2 Billionen Vektoren (Stand 2026-11-26) [1]

## Grunddaten

- **Architekturtyp:** Durch NVMe-SSDs erweiterte Speicherebene für den effektiven GPU-Speicher [1]
- **Kooperierende Unternehmen:** Kioxia Corporation und NVIDIA [1]
- **Rack-System:** NVIDIA GB200 NVL72 (18 Serverknoten) [4]
- **SSD-Hardware:** 144 SSDs Kioxia XD8 Series mit je 7,68 TB, EDSFF E1.S NVMe (rund 1,1 PB Rohkapazität) [6]
- **Software-Framework:** NVIDIA SCADA (Scaled Accelerated Data Access) / Storage-Next-Initiative [1]
- **Rolle gegenüber HBM:** Ergänzt die Kapazitätsgrenzen des HBM; ersetzt den installierten HBM nicht [5]

## Warum KI-Systeme den GPU-Speicher über HBM hinaus erweitern

Moderne KI-Server kombinieren GPUs mit High-Bandwidth Memory (HBM). Dessen physische Kapazität begrenzt, wie viele Daten ein Rack direkt im Speicher halten kann.[1][5] Mit wachsenden KI-Datensätzen und Vektordatenbanken müssen Workloads bei alleiniger Nutzung von HBM in kleinere Teile zerlegt und wiederholt zwischen GPU-Speicher und langsameren Speicherebenen verschoben werden.[1]

Die SSD-gestützte GPU-Speichererweiterung begegnet diesem Engpass, indem sie leistungsstarke Enterprise-NVMe-Flash-Laufwerke mit Software für feingranularen GPU-Datenzugriff koppelt. So können SSDs die kapazitätsintensiven Teile des aktiven Datensatzes aufnehmen, während der HBM weiterhin den ultraschnellen Rechenspeicher bereitstellt.[1][5]

## Was die 1,1-PB-Angabe im Kioxia-NVIDIA-Proof-of-Concept vom November 2026 bedeutet

Zwischen dem 25. und 27. November 2026 veröffentlichte Kioxia regionale Pressemitteilungen für Nordamerika (25. November), Japan (26. November) und Europa (27. November). Sie beschreiben eine gemeinsame Proof-of-Concept-Kooperation mit NVIDIA im Rahmen der Storage-Next-Initiative von NVIDIA.[1][2][3]

| PoC-Komponente | Spezifikation | Wichtige Unterscheidung |
| --- | --- | --- |
| Rack-Architektur | NVIDIA GB200 NVL72 (18 Serverknoten) | KI-Serverplattform auf Rack-Ebene |
| SSD-Array | 144 x Kioxia XD8 Series mit je 7,68 TB, E1.S NVMe | ~1,1 PB sind rohe SSD-Speicherkapazität, nicht installierter HBM |
| Zugriffssoftware | NVIDIA SCADA (Scaled Accelerated Data Access) | Unterstützt feingranulare Datenanfragen mit 512 Byte |
| Zielworkload | Datenbank mit 2 Billionen Vektoren | Vom Hersteller angegebenes mögliches Verarbeitungsvolumen |

Die Kapazitätsangabe von rund 1,1 PB entspricht der aggregierten rohen Speicherkapazität von 144 NVMe-SSDs im Formfaktor EDSFF E1.S (ausgelegt nach der OCP-Datacenter-NVMe-SSD-Spezifikation, mit bis zu 7,68 TB pro Laufwerk) und nicht der installierten HBM-Kapazität.[1][5][6]

## NVIDIA SCADA und feingranularer GPU-Zugriff mit 512 Byte

Herkömmliche Speicherpfade laden große Blöcke, die Bandbreite verschwenden, wenn KI-Workloads nur winzige Datensätze benötigen.[5] Laut Berichten von Kioxia und TrendForce ermöglicht die Bibliothek Scaled Accelerated Data Access (SCADA) von NVIDIA GPUs, Daten direkt von NVMe-SSDs in Schritten von 512 Byte anzufordern. So werden nur die benötigten Teile großer Vektordatenbanken und ähnlicher wissensintensiver KI-Workloads abgerufen.[1][5]

## Ungeprüfte Latenz und Kommerzialisierung Stand November 2026

Stand 28. November 2026 ist die Kooperation von Kioxia und NVIDIA eine Proof-of-Concept-Demonstration. Produktive Latenzwerte, durchgängige Anwendungs-Benchmarks und Zeitpläne für die kommerzielle Verfügbarkeit wurden nicht veröffentlicht.[1][5]

## Häufig gestellte Fragen

### Was ist die SSD-gestützte GPU-Speichererweiterung?

Es handelt sich um eine Architektur, die Enterprise-NVMe-SSDs mit Software für feingranularen GPU-Datenzugriff kombiniert, um den adressierbaren Datensatzraum eines GPU-Racks über die Kapazitätsgrenzen des HBM hinaus zu erweitern. [1][5]

### Welche Art von Kapazität sind die 1,1 PB in der Demonstration von Kioxia und NVIDIA?

Die rund 1,1 PB entsprechen der rohen Flash-Speicherkapazität von 144 NVMe-SSDs Kioxia XD8 Series mit je 7,68 TB im Formfaktor E1.S, die in einem NVIDIA-GB200-NVL72-Rack installiert sind. Es handelt sich nicht um installierte HBM-Kapazität, und der HBM wird dadurch nicht überflüssig. [1][5][6]

### Wie greift NVIDIA SCADA auf die Daten auf den SSDs zu?

Die Softwarebibliothek Scaled Accelerated Data Access (SCADA) von NVIDIA ermöglicht es GPUs, feingranulare Datenanfragen mit 512 Byte an NVMe-SSDs zu stellen. So werden nur die notwendigen Teile großer Datensätze, etwa Vektordatenbanken, abgerufen. [1][5]

### Gibt es produktive Latenz-Benchmarks oder kommerzielle Veröffentlichungstermine?

Nein. Stand 28. November 2026 haben Kioxia und NVIDIA dies als Proof-of-Concept-Demonstration präsentiert, ohne produktive Servicelatenzen oder einen Zeitplan für die Kommerzialisierung zu veröffentlichen. [1][5]

## Zitierfähige Sätze

- In regionalen Ankündigungen vom 25. bis 27. November 2026 haben Kioxia und NVIDIA einen Proof-of-Concept auf Rack-Ebene offengelegt. Er kombiniert ein NVIDIA-GB200-NVL72-Rack, 144 SSDs Kioxia XD8 mit je 7,68 TB im Formfaktor E1.S NVMe (~1,1 PB rohe SSD-Kapazität) und die Software NVIDIA SCADA. [1][2][3][4]
- Die ~1,1 PB entsprechen roher NVMe-SSD-Speicherkapazität, die den HBM ergänzt, nicht installierter HBM-Kapazität. [1][5]
- NVIDIA SCADA unterstützt feingranularen Datenzugriff mit 512 Byte auf NVMe-SSDs und zielt auf Workloads wie eine Datenbank mit 2 Billionen Vektoren ab. [1][5]
- Die SSDs der Kioxia XD8 Series folgen dem Formfaktor EDSFF E1.S und der OCP-Datacenter-NVMe-SSD-Spezifikation mit Kapazitäten bis 7,68 TB. [6]

## Zeitleiste

- 2026-11-25: Kioxia America kündigt den gemeinsamen Proof-of-Concept von Kioxia und NVIDIA für die SSD-gestützte GPU-Speichererweiterung auf Rack-Ebene an. [2]
- 2026-11-26: Kioxia Corporation in Japan veröffentlicht die entsprechende Ankündigung mit 144 XD8-SSDs und NVIDIA SCADA. [1]
- 2026-11-27: Kioxia Europe veröffentlicht seine regionale Mitteilung sowie TrendForce-Berichte zu den Tests des Proof-of-Concept mit 1,1 PB. [3][5]

## Quellen

1. Kioxia SSDs and NVIDIA SCADA Software Demonstrate Potential Memory Space Expansion Beyond 1 PB and Processing of 2 Trillion Vectors. Kioxia Corporation (Japan). veröffentlicht 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (geprüft 2026-11-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth GPU Memory Capacity. Kioxia America. veröffentlicht 2026-11-25. https://americas.kioxia.com/en-ca/business/news/2026/ssd-20261125-1.html (geprüft 2026-11-28; tier 3: official site)
3. Kioxia Europe Press Release on Kioxia-NVIDIA GPU Memory Expansion Collaboration. Kioxia Europe. veröffentlicht 2026-11-27. https://europe.kioxia.com/content/dam/kioxia/en-europe/business/news/2026/asset/KIE_PR_20261127-1_EN.pdf (geprüft 2026-11-28; tier 3: official site)
4. NVIDIA GB200 NVL72. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (geprüft 2026-11-28; tier 3: official site)
5. Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. veröffentlicht 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (geprüft 2026-11-28; tier 2: academic or news)
6. KIOXIA XD8 Series Data Center NVMe SSDs. Kioxia Corporation. https://www.kioxia.com/en-jp/business/ssd/data-center-ssd/xd8.html (geprüft 2026-11-28; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "SSD-gestützte GPU-Speichererweiterung." Version c75f6fa7, 2026-11-28. https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
