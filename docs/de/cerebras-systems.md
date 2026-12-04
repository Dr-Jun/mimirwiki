---
title: "Cerebras Systems"
subtitle: "US-amerikanisches KI-Hardwareunternehmen, das Prozessoren auf Waferebene und Inferenzsysteme entwickelt"
canonical_url: https://mimirwiki.com/de/wiki/cerebras-systems
language: de
page_class: entity
revision_sha256: 7cd3d2d56154584ec64129e80cc96c4d55e65ec8201cd1aa24ec30f12499f538
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/cerebras-systems.md
  txt: https://mimirwiki.com/de/wiki/cerebras-systems.txt
  json: https://mimirwiki.com/de/wiki/cerebras-systems.json
  jsonld: https://mimirwiki.com/de/wiki/cerebras-systems.jsonld
translations:
  en: https://mimirwiki.com/wiki/cerebras-systems
  ko: https://mimirwiki.com/ko/wiki/cerebras-systems
  ja: https://mimirwiki.com/ja/wiki/cerebras-systems
  zh: https://mimirwiki.com/zh/wiki/cerebras-systems
  es: https://mimirwiki.com/es/wiki/cerebras-systems
  fr: https://mimirwiki.com/fr/wiki/cerebras-systems
  pt: https://mimirwiki.com/pt/wiki/cerebras-systems
  ru: https://mimirwiki.com/ru/wiki/cerebras-systems
  it: https://mimirwiki.com/it/wiki/cerebras-systems
  hi: https://mimirwiki.com/hi/wiki/cerebras-systems
  ar: https://mimirwiki.com/ar/wiki/cerebras-systems
---

# Cerebras Systems

> Cerebras Systems (NASDAQ: CBRS) ist ein KI-Halbleiter- und Systemhersteller mit Sitz in Sunnyvale, Kalifornien, der für seine Wafer-Scale-Engine-Prozessoren und CS-3-Systeme bekannt ist. Am 1. Dezember 2026 kündigten Cerebras und NVIDIA eine mehrjährige Zusammenarbeit an, bei der NVIDIA Dynamo die Prompt-Verarbeitung auf NVIDIA GB300 NVL72 und die Token-Generierung auf Cerebras CS-3 koordiniert.

Cerebras Systems (NASDAQ: CBRS) ist ein US-amerikanisches Unternehmen für KI-Hardware mit Sitz in Sunnyvale, Kalifornien. Es entwickelt KI-Chips auf Waferebene unter dem Namen Wafer-Scale Engine (WSE) sowie Rechnersysteme in Rack-Größe. Die Systeme sind für das Training neuronaler Netze und für Inferenz mit geringer Latenz ausgelegt. Dazu gehören auch Konfigurationen für disaggregierte Inferenz, bei denen die Prompt-Verarbeitung und die Token-Generierung getrennt ablaufen. Am 1. Dezember 2026 kündigten Cerebras Systems und NVIDIA eine mehrjährige Zusammenarbeit an, die beschleunigte Rechentechnik und Dynamo-Software von NVIDIA mit Cerebras-Systemen für die Inferenz in KI-Agentensystemen kombiniert.

**Auch bekannt als:** Cerebras, CBRS

## Wichtige Fakten

- **Unternehmenssitz:** Sunnyvale, Kalifornien, USA [5]
- **Börsenkürzel:** NASDAQ: CBRS (Stand 2026-12-01) [1]
- **Zentraler Prozessor:** Wafer-Scale Engine (WSE-3) (Stand 2026-12-03) [6]
- **Zusammenarbeit mit NVIDIA:** Am 1. Dezember 2026 angekündigt (Stand 2026-12-01) [1]

## Grunddaten

- **Unternehmensname:** Cerebras Systems [1]
- **Börsenkürzel:** NASDAQ: CBRS (Stand 2026-12-01) [1]
- **Unternehmenssitz:** 1237 E. Arques Ave, Sunnyvale, Kalifornien [5]
- **Mitgründer und CTO:** Sean Lie (Stand 2026-12-01) [1]
- **Aktuelles System:** CS-3 (WSE-3) (Stand 2026-12-03) [6]
- **Für 2027 geplante Systeme:** CS-4 und CS-5 (Stand 2026-12-01) [1]
- **Cluster-Komponenten:** CS-X, MemoryX, SwarmX [6]
- **Zentrale Software der Zusammenarbeit:** NVIDIA Dynamo (für disaggregierte Inferenz) (Stand 2026-12-01) [1]

## Architektur auf Waferebene und Cluster-Aufbau bei Cerebras Systems

Cerebras Systems baut KI-Rechencluster mit Wafer-Scale-Engine-Prozessoren (WSE), die in rackmontierten Knoten der CS-Serie untergebracht sind.[6] Laut Entwicklerdokumentation verwendet das CS-3-System den WSE-3-Prozessor, führt eine neue Befehlssatzarchitektur ein und erweitert die SIMD-Breite (Single Instruction, Multiple Data). Gegenüber dem CS-2 steigt die Zahl der Rechenkerne um 20 % und die Bandbreite für ein- und ausgehende Daten um 30 %.[6]

Ein Cerebras Wafer-Scale Cluster verbindet Rechenknoten der CS-Serie mit MemoryX zum Speichern und Streamen von Modellgewichten, SwarmX zur Vernetzung mehrerer CS-Knoten sowie Servern für die Vorverarbeitung der Eingabedaten und für die Verwaltung.[6] Die Architektur soll das Training neuronaler Netze und die Inferenz auf eine große Zahl von Rechenkernen skalieren, ohne die bei verteilten GPU-Systemen übliche Aufteilung des Speichers zu erfordern.[6]

## Disaggregierte Inferenz bei Cerebras Systems

Cerebras Systems stellte am 17. November 2026 in einem technischen Blogbeitrag die disaggregierte Inferenz vor. Dabei laufen die beiden Phasen der Inferenz eines KI-Modells auf unterschiedlichen Hardwaretypen ab.[4] Bei einer Inferenzanfrage verarbeitet die erste Phase den Eingabeprompt (Prefill) und erzeugt einen Zwischenzustand des Modells. In der zweiten Phase wird die Antwort erzeugt, indem Ausgabetokens nacheinander generiert werden (Decode).[4]

Laut Cerebras Systems können Betreiber von Rechenzentren mit begrenzter Stromversorgung den Token-Durchsatz pro Megawatt steigern, indem sie GPUs für Prefill und Cerebras-Systeme für Decode einsetzen. Die Generierungsgeschwindigkeit der Cerebras-Systeme bleibt dabei erhalten.[4] Cerebras gab an, dass die disaggregierte Konfiguration im Produktivbetrieb der Cerebras Inference Cloud bei gleicher Generierungsgeschwindigkeit fünfmal so viele Tokens pro Megawatt lieferte. Das Unternehmen wies darauf hin, dass die beobachteten Beschleunigungen je nach Arbeitslast, Konfiguration, Messzeitpunkt und getesteten Modellen variieren.[4][5]

## Mehrjährige Zusammenarbeit zwischen Cerebras Systems und NVIDIA

Am 1. Dezember 2026 kündigten Cerebras Systems und NVIDIA gemeinsam eine mehrjährige strategische Zusammenarbeit an, um die Inferenz in KI-Agentensystemen mit einer disaggregierten Architektur zu beschleunigen.[1][2] NVIDIA-Vizepräsident Ian Buck hob die Partnerschaft auch in seinem Vortrag auf der GTC in Washington, D.C., am 1. Dezember 2026 hervor. Er erläuterte, dass die Software NVIDIA Dynamo die Inferenzaufgaben auf Systeme von NVIDIA und Cerebras verteilt.[3]

In der von beiden Unternehmen angekündigten ersten Konfiguration übernehmen NVIDIA GB300 NVL72 in Rack-Größe die Prompt-Verarbeitung (Prefill) und Cerebras CS-3 die Token-Generierung (Decode). NVIDIA Dynamo koordiniert beide Phasen und überträgt den Schlüssel-Wert-Zustand (KV-Zustand) innerhalb eines vernetzten Clusters.[1][2] Sean Lie, Mitgründer und CTO von Cerebras, erklärte, dass Reasoning-Modelle mehr Tokens erzeugen und KI-Agenten größere Kontexte über mehrere Schritte hinweg mitführen. Dadurch eigneten sich disaggregierte Konfigurationen mit unterschiedlichen Hardwaretypen für Dienste mit KI-Agenten.[1]

## Produktplanung von Cerebras Systems für 2027 und Stand der Einführung

Cerebras Systems und NVIDIA erklärten am 1. Dezember 2026, dass die gemeinsame Lösung für disaggregierte Inferenz noch 2026 in der Cerebras Cloud verfügbar sein werde und die Einführung in Kundenrechenzentren bereits begonnen habe.[1][2] Die Planung für 2027 sieht vor, NVIDIA Vera Rubin NVL72 mit den kommenden Cerebras-Systemen CS-4 und CS-5 zu kombinieren. Zugleich prüfen beide Unternehmen NVIDIA NVLink Fusion und die offene Rack-Architektur NVIDIA MGX.[1][2]

Bis zum 3. Dezember 2026 hatten Cerebras Systems und NVIDIA in ihren öffentlichen Mitteilungen weder genaue Installationstermine bei Kunden noch Preise, Angaben zum Umfang der Nutzung durch Kunden oder unabhängige Benchmarks Dritter für den gemeinsamen Einsatz von GB300 NVL72 und CS-3 veröffentlicht.[1][2][5]

## Häufig gestellte Fragen

### Was stellt Cerebras Systems her?

Cerebras Systems baut KI-Prozessoren auf Waferebene, sogenannte Wafer-Scale Engines (WSE), sowie komplette Rechnersysteme wie das CS-3. Zum Angebot gehört auch die Cluster-Infrastruktur MemoryX und SwarmX für KI-Training und Inferenz. [6]

### Was bedeutet disaggregierte Inferenz bei der Zusammenarbeit zwischen Cerebras und NVIDIA?

Bei der disaggregierten Inferenz wird eine KI-Anfrage in zwei Phasen auf unterschiedlicher Hardware verarbeitet. NVIDIA GB300 NVL72 verarbeitet den Eingabeprompt (Prefill), Cerebras CS-3 erzeugt die Ausgabetokens (Decode). Die Software NVIDIA Dynamo koordiniert beide Phasen. [1][4]

### Was planen Cerebras und NVIDIA für 2027?

Für 2027 ist vorgesehen, NVIDIA Vera Rubin NVL72 mit den Cerebras-Systemen CS-4 und CS-5 zu kombinieren. Außerdem prüfen die Unternehmen NVIDIA NVLink Fusion und die offene Rack-Architektur NVIDIA MGX. [1][2]

### Ist die gemeinsame Lösung von Cerebras und NVIDIA bereits im Einsatz?

Beide Unternehmen gaben am 1. Dezember 2026 bekannt, dass die Einführung in Kundenrechenzentren begonnen habe und die Lösung noch 2026 in der Cerebras Cloud verfügbar sein werde. Genaue Installationstermine und Preise wurden nicht veröffentlicht. [1][2]

## Zitierfähige Sätze

- Cerebras Systems (NASDAQ: CBRS) hat seinen Sitz in der 1237 E. Arques Ave in Sunnyvale, Kalifornien. [1][5]
- Das Cerebras-System CS-3 verwendet den WSE-3-Prozessor und bietet gegenüber dem CS-2 20 % mehr Rechenkerne sowie 30 % mehr Bandbreite für ein- und ausgehende Daten. [6]
- Am 17. November 2026 berichtete Cerebras, dass seine disaggregierte Inferenzkonfiguration im Produktivbetrieb fünfmal so viele Tokens pro Megawatt lieferte. [4]
- Am 1. Dezember 2026 kündigten Cerebras Systems und NVIDIA eine mehrjährige Zusammenarbeit an, bei der NVIDIA Dynamo die Prompt-Verarbeitung (Prefill) auf NVIDIA GB300 NVL72 und die Token-Generierung (Decode) auf Cerebras CS-3 koordiniert. [1][2]
- Die Planung von Cerebras und NVIDIA für 2027 sieht den gemeinsamen Einsatz von NVIDIA Vera Rubin NVL72 und den Cerebras-Systemen CS-4 und CS-5 vor. [1][2]

## Zeitleiste

- 2026-11-17: Cerebras veröffentlicht einen Blogbeitrag zur disaggregierten Inferenz, der beschreibt, wie GPUs für Prefill und Cerebras-Systeme für Decode im Produktivbetrieb zusammenarbeiten. [4]
- 2026-12-01: Cerebras Systems und NVIDIA kündigen eine mehrjährige Zusammenarbeit zur disaggregierten Inferenz in KI-Agentensystemen mit GB300 NVL72, CS-3 und NVIDIA Dynamo an. [1][2][3]

## Quellen

1. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. Cerebras Systems. veröffentlicht 2026-12-01. https://www.cerebras.ai/press-release/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (geprüft 2026-12-03; tier 3: official site)
2. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. NVIDIA Newsroom. veröffentlicht 2026-12-01. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (geprüft 2026-12-03; tier 3: official site)
3. NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit. NVIDIA Blog. veröffentlicht 2026-12-01. https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/ (geprüft 2026-12-03; tier 3: official site)
4. Cerebras Launches Disaggregated Inference. Cerebras Systems. veröffentlicht 2026-11-17. https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference (geprüft 2026-12-03; tier 3: official site)
5. Cerebras Official Website. Cerebras Systems. https://www.cerebras.ai/ (geprüft 2026-12-03; tier 3: official site)
6. Cerebras Wafer-Scale Cluster - Cerebras Developer Documentation. Cerebras Systems. https://training-api.cerebras.ai/en/latest/wsc/Concepts/how-cerebras-works.html (geprüft 2026-12-03; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Cerebras Systems." Version 7cd3d2d5, 2026-12-03. https://mimirwiki.com/de/wiki/cerebras-systems
