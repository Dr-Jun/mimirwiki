---
title: "AWS Trainium"
subtitle: "Von Amazon Web Services entwickelte Familie maßgeschneiderter KI-Trainings- und Inferenzbeschleuniger für Rechenzentren"
canonical_url: https://mimirwiki.com/de/wiki/aws-trainium
language: de
page_class: entity
revision_sha256: 6c17423386219ba2ff44f145a7fc3bcfa9977e316e56ba24c9f221401d32a85f
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/aws-trainium.md
  txt: https://mimirwiki.com/de/wiki/aws-trainium.txt
  json: https://mimirwiki.com/de/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/de/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS Trainium

> Mit den Generationen Trn1, Trn2 und der im 3-nm-Verfahren gefertigten Trainium3-Generation (skalierbar auf bis zu 144 Chips pro Trn3 UltraServer) wird AWS Trainium über das AWS Neuron SDK programmiert, das PyTorch, JAX, HuggingFace und vLLM unterstützt. Am 1. Dezember 2026 stellte Amazon auf der AWS re:Invent Trainium3SR in begrenzter Vorschau vor, wobei Trainium3 für den Prompt-Prefill mit einem spezialisierten SRAM-basierten Chip für das Token-Decoding kombiniert wird; laut Amazon werden mit Amazon Ergo bis zu 2.200 Ausgabetoken pro Sekunde erreicht. Zudem gab Amazon an, dass Trainium4 vor einer für 2027 geplanten Einführung die zehnfache Rechenleistung von Trainium3 anstrebt.

AWS Trainium ist eine von Amazon Web Services (AWS) entwickelte Familie maßgeschneiderter KI-Beschleuniger für Rechenzentren, die für Deep-Learning-Trainings- und Inferenz-Workloads auf Amazon EC2 und Amazon Bedrock konzipiert ist.

**Auch bekannt als:** Trainium, Trainium3, Trainium3SR, Trainium4

## Wichtige Fakten

- **Entwickler:** Amazon Web Services (AWS) [1]
- **Trn3 UltraServer-Skala:** Bis zu 144 3-nm-Trainium3-Chips (362 FP8 PFLOPs) [4]
- **Ankündigung Trainium3SR:** 1. Dezember 2026 (SRAM-Decode-Begleitchip) [1]
- **Ziel für Trainium4:** 10x Trainium3-Rechenleistung; Marktstart 2027 geplant (Stand 2026-12-02) [1]
- **Software-Stack:** AWS Neuron SDK (PyTorch, JAX, vLLM, NKI) [5]

## Grunddaten

- **Produktfamilie:** AWS Trainium [1]
- **Entwickler:** Amazon Web Services (AWS) [1]
- **Kategorie:** KI-Trainings- und Inferenzbeschleuniger für Rechenzentren [4]
- **Generationen:** Trn1, Trn2, Trainium3 (3 nm), Trainium3SR, Trainium4 [1]
- **Trn3 UltraServer:** Bis zu 144 Chips; NeuronSwitch-v1; 2 TB/s pro Chip [4]
- **Rolle von Trainium3SR:** Trainium3-Prefill + SRAM-basiertes Chip-Decoding [1]
- **Trainium4-Prognose:** 10x Trainium3-Rechenleistung (Herstellerziel, 2027) [1]
- **SDK:** AWS Neuron SDK [5]

## Überblick über AWS Trainium und das Custom-Silicon-Portfolio von AWS

AWS Trainium ist die speziell entwickelte KI-Beschleunigerfamilie von Amazon Web Services für das Training und den Betrieb großskaliger Modelle für maschinelles Lernen und generative KI.[1][4] Zusammen mit den Graviton-Prozessoren für allgemeine Rechenaufgaben und den Nitro-Chips für Sicherheit und Netzwerktechnik bildet Trainium einen Teil des Custom-Silicon-Portfolios von Amazon, das laut Amazon im zweiten Quartal 2026 eine annualisierte Umsatzrate von über 25 Milliarden US-Dollar überschritt.[1]

Über mehrere Generationen hinweg hat AWS Trn1-Instances (mit bis zu 16 Trainium-Chips und 100-Gbps-Netzwerk), Trn2 UltraServers sowie Trn3 UltraServers auf Basis des ersten 3-nm-KI-Chips von AWS, Trainium3, bereitgestellt.[4][6]

## AWS Trainium3 UltraServers und AWS Neuron SDK

Laut AWS-EC2-Dokumentation skalieren Amazon EC2 Trn3 UltraServers auf bis zu 144 Trainium3-Chips mit bis zu 362 FP8 PFLOPs und sind über NeuronSwitch-v1 sowie NeuronLink-v4 mit 2 TB/s Bandbreite pro Chip verbunden, wobei sie über EC2 UltraClusters 3.0 hinweg skalieren.[4] AWS gibt an, dass Trn3 UltraServers bis zu 4,4-mal mehr Leistung, eine 3,9-mal höhere Speicherbandbreite und eine 4-mal bessere Energieeffizienz pro Watt bieten als Trn2 UltraServers.[4]

Workloads auf Trainium laufen über das AWS Neuron SDK, das einen auf Open Source basierenden Compiler, eine Laufzeitumgebung, Profiling-Tools (Neuron Explorer) und das Neuron Kernel Interface (NKI) mit nativer Unterstützung für PyTorch, JAX, HuggingFace Optimum Neuron und vLLM ohne Codeänderungen bereitstellt.[4][5]

## Inferenzarchitektur von AWS Trainium3SR und Trainium4-Roadmap

Am 1. Dezember 2026 stellte Amazon auf der AWS re:Invent Trainium3SR in begrenzter Vorschau vor, um den Engpass bei der Speicherbandbreite während der Tokenerzeugung zu beheben.[1][2][3] Im disaggregierten Inferenz-Stack von Trainium3SR übernimmt Trainium3 das rechenintensive Prompt-Prefill, während ein spezialisierter On-Chip-SRAM-Begleitchip die Decode-Phase ausführt, verbunden durch ein einziges Hochgeschwindigkeits-Scale-out-Netzwerk und SDK.[1] Amazon berichtete, dass sein Open-Weight-Modell Amazon Ergo allein auf Trainium3 über 400 Ausgabetoken pro Sekunde und in Kombination mit Trainium3SR bis zu 2.200 Ausgabetoken pro Sekunde generiert.[1][7]

In derselben Ankündigung vom 1. Dezember erklärte Amazon, dass sein Beschleuniger der nächsten Generation, Trainium4, vor einer für 2027 geplanten Markteinführung (prognostiziert für die zweite Jahreshälfte 2027) die zehnfache Rechenleistung von Trainium3 für Training und Inferenz anstrebt.[1]

## Unbestätigte Leistungs- und Verfügbarkeitsangaben zu AWS Trainium

Sämtliche Leistungsvergleiche für Trainium3, Trainium3SR (einschließlich der Angabe von 2.200 Token pro Sekunde für Amazon Ergo) sowie das Ziel der zehnfachen Rechenleistung für Trainium4 sind mit Stand vom 2. Dezember 2026 vom Anbieter genannte Spezifikationen oder Entwicklungsziele.[1][4]

Unabhängige Benchmarks Dritter für Trainium3SR, Termine für die allgemeine Verfügbarkeit (GA), Liefermengen sowie öffentliche On-Demand-Preise für Trainium3SR und Trainium4 sind weiterhin unbestätigt.[1][2]

## Häufig gestellte Fragen

### Wie teilen Trainium3 und Trainium3SR die KI-Inferenzarbeit auf?

Trainium3 übernimmt die rechenintensive Prefill-Phase (Einlesen des Prompts), während der spezialisierte SRAM-basierte Chip von Trainium3SR die durch Speicherbandbreite begrenzte Decode-Phase (Erzeugung der Ausgabetoken) innerhalb eines einzigen integrierten Stacks ausführt. [1]

### Welche Leistung hat Amazon für Trainium3SR angegeben?

Amazon berichtete, dass das Modell Amazon Ergo allein auf Trainium3 mehr als 400 Ausgabetoken pro Sekunde erzielt und in Verbindung mit Trainium3SR bis zu 2.200 Ausgabetoken pro Sekunde erreicht. [1][7]

### Wie ist der aktuelle Stand bei AWS Trainium4?

Amazon erklärte am 1. Dezember 2026, dass Trainium4 die zehnfache Rechenleistung von Trainium3 anstrebt und für eine Einführung im Jahr 2027 vorgesehen ist, wobei Produktion und allgemeine Verfügbarkeit noch ausstehen. [1]

### Welche Software-Frameworks funktionieren mit AWS Trainium?

Entwickler nutzen das AWS Neuron SDK, das PyTorch, JAX, HuggingFace Transformers und Optimum Neuron, vLLM sowie benutzerdefinierte Kernel über das Neuron Kernel Interface (NKI) unterstützt. [4][5]

## Zitierfähige Sätze

- Das Custom-Silicon-Portfolio von Amazon (Trainium, Graviton und Nitro) überschritt im zweiten Quartal 2026 eine annualisierte Umsatzrate von 25 Milliarden US-Dollar. [1]
- Amazon EC2 Trn3 UltraServers skalieren auf bis zu 144 3-nm-Trainium3-Chips (362 FP8 PFLOPs) mit 2 TB/s NeuronLink-v4-Bandbreite pro Chip. [4]
- Am 1. Dezember 2026 stellte Amazon Trainium3SR vor und kombinierte dabei Trainium3 für den Prefill mit einem spezialisierten SRAM-basierten Chip für das Decoding. [1][2][3]
- Amazon berichtete, dass Amazon Ergo auf Trainium3 und Trainium3SR zusammen bis zu 2.200 Ausgabetoken pro Sekunde erreicht, verglichen mit über 400 Token pro Sekunde auf Trainium3 allein. [1][7]
- Amazon gab an, dass Trainium4 vor einer für 2027 geplanten Markteinführung die zehnfache Rechenleistung von Trainium3 anstrebt. [1]

## Zeitleiste

- 2026-Q2: Das Custom-Silicon-Portfolio von AWS (Trainium, Graviton, Nitro) überschreitet eine annualisierte Umsatzrate von 25 Milliarden US-Dollar. [1]
- 2026-12-01: Amazon stellt Trainium3SR (SRAM-basierter Decode-Begleitchip) auf der AWS re:Invent vor und aktualisiert das Ziel der zehnfachen Rechenleistung von Trainium4 für 2027. [1][2][3]
- 2027: Geplantes Einführungsfenster für AWS Trainium4. [1]

## Quellen

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). veröffentlicht 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (geprüft 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. veröffentlicht 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (geprüft 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). veröffentlicht 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (geprüft 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (geprüft 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (geprüft 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (geprüft 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). veröffentlicht 2026-12-01. https://www.aboutamazon.com/amazon-ergo (geprüft 2026-12-02; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "AWS Trainium." Version 6c174233, 2026-12-02. https://mimirwiki.com/de/wiki/aws-trainium
