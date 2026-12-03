---
title: "AWS AI Factories"
subtitle: "Dedizierte, von AWS verwaltete KI-Infrastruktur in Kundenrechenzentren"
canonical_url: https://mimirwiki.com/de/wiki/aws-ai-factories
language: de
page_class: entity
revision_sha256: 4e850623331b3858c3a944e4017ffd8f4842d29086bc76564e908fa53179e1d7
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/de/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/de/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/de/wiki/aws-ai-factories.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-ai-factories
  ko: https://mimirwiki.com/ko/wiki/aws-ai-factories
  ja: https://mimirwiki.com/ja/wiki/aws-ai-factories
  zh: https://mimirwiki.com/zh/wiki/aws-ai-factories
  es: https://mimirwiki.com/es/wiki/aws-ai-factories
  fr: https://mimirwiki.com/fr/wiki/aws-ai-factories
  pt: https://mimirwiki.com/pt/wiki/aws-ai-factories
  ru: https://mimirwiki.com/ru/wiki/aws-ai-factories
  it: https://mimirwiki.com/it/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
  ar: https://mimirwiki.com/ar/wiki/aws-ai-factories
---

# AWS AI Factories

> AWS AI Factories stellt dedizierte, vollständig verwaltete KI-Hardware und AWS-Dienste im Kundenrechenzentrum bereit. Der Kunde stellt Fläche, Strom und Kühlung bereit, AWS betreibt Trainium- und NVIDIA-GPU-Cluster, das Netzwerk und Amazon Bedrock. Seit dem 2. Dezember 2026 sind dort über Amazon Bedrock auch Modelle von Anthropic (Claude) und OpenAI lokal verfügbar.

AWS AI Factories ist ein verwalteter Infrastrukturdienst von Amazon Web Services (AWS). AWS installiert und betreibt dedizierte Rechen-, Netzwerk- und Speicherressourcen sowie KI-Softwaredienste im eigenen Rechenzentrum des Kunden oder an einem von ihm genutzten Colocation-Standort. Der Dienst wurde am 2. Dezember 2025 vorgestellt. Die Kunden stellen Stellfläche, Stromversorgung und Kühlung bereit. AWS verwaltet die Hardware und Dienste nach den Betriebs- und Sicherheitsstandards seiner AWS-Regionen. Am 2. Dezember 2026 gab AWS bekannt, dass Modelle von Anthropic (Claude) und OpenAI über Amazon Bedrock lokal in AWS AI Factories verfügbar sind. Die Inferenz findet vor Ort statt, und Eingaben und Ausgaben verbleiben im Kundenrechenzentrum. AWS und Anthropic stellten außerdem den separaten Dienst Claude Managed Agents for Amazon Bedrock als öffentliche Vorschau in 14 AWS-Regionen vor.

**Auch bekannt als:** Amazon Web Services AI Factories, AI Factories

## Wichtige Fakten

- **Erstvorstellung:** 2025-12-02 [1]
- **Claude und OpenAI hinzugefügt:** 2026-12-02 [2]
- **Bereitstellungsdauer:** Etwa 3 bis 6 Monate nach Übergabe des Standorts (Stand 2026-12-03) [4]
- **Sicherheitsisolierung:** Zero Operator Access mit AWS Nitro v7 (Stand 2026-12-03) [6]
- **Preismodell:** Individuelle Preisgestaltung nach Prüfung des Kundenbedarfs (Stand 2026-12-03) [4]

## Grunddaten

- **Anbieter:** Amazon Web Services (AWS) [1]
- **Bereitstellungsort:** Kundeneigene Rechenzentren oder Colocation-Rechenzentren [4]
- **Aufgaben des Kunden:** Bereitstellung von Stellfläche, Stromversorgung und Kühlung [5]
- **KI-Beschleuniger:** AWS Trainium (Trn3 und Trn4 UltraServers) und NVIDIA-GPUs (P6/P7 UltraServers) (Stand 2026-12-03) [4]
- **Zentrale KI-Dienste:** Amazon Bedrock, Amazon SageMaker AI [4]
- **Modellpartner für den lokalen Betrieb:** Anthropic (Claude) und OpenAI (Verfügbarkeit je nach geografischem Gebiet) (Stand 2026-12-03) [2]
- **Netzwerkanbindung:** Elastic Fabric Adapter (EFA), NVLink, privater AWS Direct Connect PoP [4]
- **Speicherdienste:** Amazon S3 Express One Zone, Amazon EBS, Amazon FSx for Lustre [4]
- **Verwaltungszugriff:** Reguläre AWS Management Console und APIs der übergeordneten AWS-Region [4]

## AWS AI Factories: Überblick und Infrastrukturarchitektur

AWS AI Factories ist ein Dienst für dedizierte lokale KI-Infrastruktur, den Amazon Web Services am 2. Dezember 2025 einführte. Er richtet sich an Unternehmen, regulierte Branchen und Einrichtungen des öffentlichen Sektors mit strengen Anforderungen an den Speicherort von Daten und die Datensouveränität.[1][3] Die Kunden stellen in eigenen oder über einen Colocation-Anbieter angemieteten Rechenzentren Stellfläche, Stromversorgung und Kühlung bereit. AWS übernimmt die Bereitstellung und den vollständigen Betrieb der Hard- und Software gemäß dienstspezifischen Service-Level-Vereinbarungen (Service Level Agreements, SLAs).[4][5][6]

Jede AWS AI Factory basiert auf derselben von AWS entwickelten Rechen-, Netzwerk- und Speicherarchitektur wie die öffentlichen AWS-Regionen. In berechtigten AWS-Konten der Kunden wird sie neben den Verfügbarkeitszonen angezeigt und ist über die reguläre AWS Management Console und die APIs der übergeordneten AWS-Region zugänglich.[4] Zu den in den AWS-FAQ aufgeführten KI-Beschleunigern zählen [AWS Trainium](https://mimirwiki.com/de/wiki/aws-trainium) (`Trn3 UltraServers` und `Trn4 UltraServers`) und GPUs von [NVIDIA](https://mimirwiki.com/de/wiki/nvidia) (`P6-B300`, `P7-Rubin`, `P6e-GB200 UltraServers`, `P6e-GB300 UltraServers` und `P7-VeraRubin UltraServers`). Hinzu kommen die Amazon-EC2-Instanzfamilien für allgemeine Zwecke (`M`), rechenintensive (`C`), arbeitsspeicherintensive (`R`) und speicherintensive Anwendungen (`I`).[4]

Die Netzwerkinfrastruktur umfasst ein blockierungsfreies Elastic-Fabric-Adapter-Netzwerk (EFA) im Petabitbereich, NVLink, einen privaten AWS Direct Connect Point of Presence (PoP) im Rechenzentrum für die lokale Anbindung sowie Verbindungen über das AWS Global Network zur übergeordneten AWS-Region.[3][4] Zu den Speicherdiensten gehören Verzeichnis-Buckets von Amazon S3 Express One Zone, Amazon FSx for Lustre und Amazon EBS (`gp3`, `gp2`, `io1`, `io2`, `st1`, `sc1`).[4] Kunden können Amazon Bedrock, Amazon SageMaker AI, Amazon ECS, Amazon EKS, AWS Batch, NVIDIA AI Enterprise und NVIDIA Run:ai in Bereitstellungen für einen einzelnen Kunden mit mehreren AWS-Konten oder in gemeinsam genutzten Bereitstellungen für eine Gruppe vertrauenswürdiger Mandanten betreiben.[4]

## Erweiterung des lokalen Modellangebots von AWS AI Factories im Dezember 2026

Am 2. Dezember 2026 gab AWS auf der AWS re:Invent bekannt, dass [Claude](https://mimirwiki.com/de/wiki/claude)-Modelle von [Anthropic](https://mimirwiki.com/de/wiki/anthropic) und Modelle von [OpenAI](https://mimirwiki.com/de/wiki/openai) über Amazon Bedrock lokal in AWS AI Factories verfügbar sind.[2][8] Bei dieser Bereitstellungsform findet die Inferenz vollständig auf den Beschleunigern im Kundenrechenzentrum statt. Dabei kommen dieselben Amazon-Bedrock-APIs zum Einsatz wie in den AWS-Regionen. Prompts und generierte Antworten verbleiben innerhalb der Sicherheitsgrenzen des Kunden.[2][5][6]

Laut den Ankündigungen von Amazon und Anthropic gehören [Claude Opus](https://mimirwiki.com/de/wiki/claude-opus-5-5), Claude Sonnet, Claude Haiku und [Claude Fable](https://mimirwiki.com/de/wiki/claude-fable-5-2) zu den unterstützten Claude-Modellfamilien in AWS AI Factories. Die Verfügbarkeit von Claude Fable und das Modellangebot insgesamt hängen vom geografischen Standort und von den freigegebenen Gebieten ab.[2][5][6] Organisationen können zudem Anthropic-Anwendungen wie Claude Code, Claude Cowork und die Claude-Chatoberfläche mit Amazon-Bedrock-Endpunkten verbinden, die in ihrer AWS AI Factory betrieben werden.[6]

Nach Angaben von AWS und Anthropic greifen weder AWS noch externe Modellanbieter auf Kundeninhalte zu oder nutzen Kundendaten für das Modelltraining.[4][6] Zur Sicherheitsisolierung trägt AWS Nitro v7 bei, das für AWS Trainium und NVIDIA-GPUs den Zugriff durch Betreiberpersonal ausschließt (Zero Operator Access). Amazon Bedrock bietet diesen Schutz auch während der Inferenz.[6][8] Anthropic zufolge vereinbaren AWS und seine Kunden gemeinsam die Anforderungen an die Staatsangehörigkeit und die Sicherheitsfreigaben des Betriebspersonals. Für diese Bereitstellungen stehen außerdem Anthropics Enterprise Frontier Safeguards als öffentliche Betaversion zur Verfügung.[5] Amazon und Anthropic nannten Akbank (Türkei), Forlex (Brasilien) und Petrobras (Brasilien) als Organisationen, die den Einsatz von AWS AI Factories prüfen oder planen. Auf der AWS-Produktseite wird zudem HUMAIN genannt.[3][5][6]

## Vergleich von AWS AI Factories und Claude Managed Agents for Amazon Bedrock

Neben der Ankündigung zum lokalen Modellangebot in AWS AI Factories vom 2. Dezember 2026 stellten AWS und Anthropic **Claude Managed Agents for Amazon Bedrock** vor, einen separaten Dienst in öffentlicher Vorschau mit eigener Betriebsumgebung und anderem Funktionsumfang.[6][7] AWS kündigte die Vorschau am 1. Dezember 2026 an. Amazon und Anthropic stellten beide Neuerungen am 2. Dezember 2026 gemeinsam heraus.[5][6][7]

| Merkmal | AWS AI Factories (Claude über Bedrock) | Claude Managed Agents for Amazon Bedrock |
| --- | --- | --- |
| Kernangebot | Dedizierte, von AWS verwaltete KI-Hardware und Dienste im Kundenrechenzentrum | Verwaltete Laufzeitumgebung für Agenten, von Anthropic abgestimmt und von AWS betrieben |
| Betriebsumgebung | Kundeneigenes Rechenzentrum oder Colocation-Rechenzentrum (lokaler Betrieb) | Öffentliche AWS-Regionen (14 Regionen zum Start der Vorschau) |
| Verfügbarkeitsstatus (Stand 3. Dezember 2026) | In freigegebenen Gebieten nach individueller Prüfung verfügbar | Öffentliche Vorschau |
| Preisstruktur | Individuell vereinbarte Konditionen für Infrastruktur und Modelle | Keine Zusatzgebühr für Managed Agents. Kosten fallen für die Nutzung der Claude-Modelle und AWS-Ressourcen an. |
| Kontrolle und Sicherheitsisolierung | Zero Operator Access mit AWS Nitro v7. Prompts und Ausgaben bleiben vor Ort. | Agentengedächtnis und Sitzungen in Bedrock, Werkzeuge und Code im AWS-Konto des Kunden, IAM/CloudTrail/CloudWatch |

Mit Claude Managed Agents for Amazon Bedrock können Entwickler autonome Agenten definieren, die über längere Zeit laufen, Aufgaben planen, Code schreiben und ausführen, Werkzeuge aufrufen und Sitzungsinformationen über mehrere Aufgaben hinweg behalten. Gespeicherte Daten werden verschlüsselt und nicht an Anthropic weitergegeben.[6][7] AWS AI Factories stellt physische Rechenhardware in Kundenrechenzentren bereit. Claude Managed Agents läuft in 14 AWS-Regionen in Nordamerika, Südamerika, Europa und im asiatisch-pazifischen Raum.[7]

## AWS AI Factories: Bereitstellungsdauer, Preise und aktueller Umfang

Die Bereitstellung einer AWS AI Factory beginnt mit der Zusammenarbeit mit einem AWS-Kundenbetreuungsteam. Dabei werden die Anforderungen ermittelt, die Eignung des Standorts geprüft, das Rechenzentrum vorbereitet und die Hardwarekonfiguration festgelegt.[4] Sobald das Kundenrechenzentrum vorbereitet und an AWS übergeben ist, dauert die Bereitstellung laut AWS etwa 3 bis 6 Monate. Die Dauer hängt von der Komplexität der Konfiguration und der Verfügbarkeit der Komponenten ab.[4] Kunden können die Kapazität im Laufe der Zeit erweitern, auf neuere EC2-Beschleunigergenerationen umsteigen und Rechenkapazität über Amazon EC2 Capacity Reservations reservieren.[4]

Für AWS AI Factories gibt es keine öffentliche Standardpreisliste. Laut AWS werden die Preise nach einer gemeinsamen Erstprüfung für jede Bereitstellung individuell festgelegt. Maßgeblich sind der Standort, die Größe der Installation, die ausgewählten Beschleuniger und Dienste sowie die vorhandene Gebäudeinfrastruktur.[4] Die Preise für Claude- und OpenAI-Modelle in AWS AI Factories werden ebenfalls individuell festgelegt. Sie richten sich nach den gewählten Modellen und ihrer Nutzung und werden über die Kundenbetreuungsteams von Anthropic, OpenAI oder AWS vereinbart.[4] Mit Stand vom 3. Dezember 2026 sind die vollständige Liste der freigegebenen Länder und Gebiete, die genauen lokal unterstützten OpenAI-Modellvarianten, die kundenspezifischen Vertragsbedingungen und die möglichen Kombinationen der Hardwarekomponenten nicht öffentlich bekannt.[2][4][5]

## Häufig gestellte Fragen

### Wo findet die Modellinferenz statt, wenn Claude in AWS AI Factories genutzt wird?

Die Inferenz findet vollständig auf dedizierten, von AWS verwalteten Beschleunigern im kundeneigenen Rechenzentrum oder im genutzten Colocation-Rechenzentrum statt. Prompts und generierte Antworten verbleiben ebenso wie die übrigen Kundendaten innerhalb der physischen Grenzen und der Sicherheitsgrenzen des Kunden. [2][5][6]

### Wie unterscheidet sich AWS AI Factories von Claude Managed Agents for Amazon Bedrock?

AWS AI Factories stellt dedizierte physische KI-Infrastruktur und Amazon Bedrock im Kundenrechenzentrum bereit. Claude Managed Agents for Amazon Bedrock ist ein separater Cloud-Dienst in öffentlicher Vorschau, der in 14 AWS-Regionen betrieben wird und für länger laufende autonome Claude-Agenten vorgesehen ist. [6][7]

### Können AWS-Betriebspersonal oder Modellanbieter in AWS AI Factories auf Kundendaten zugreifen?

Nach Angaben von AWS und Anthropic setzen AWS Nitro v7 und Amazon Bedrock für AWS Trainium und NVIDIA-GPUs Zero Operator Access durch. Demnach greifen weder AWS-Betriebspersonal noch Modellanbieter auf Kundeninhalte zu oder verwenden sie zum Modelltraining. [2][4][6]

### Wie lange dauert die Bereitstellung einer AWS AI Factory und wie wird der Preis ermittelt?

AWS veranschlagt etwa 3 bis 6 Monate, nachdem das Kundenrechenzentrum vorbereitet und an AWS übergeben wurde. Nach einer gemeinsamen Prüfung erhalten Kunden ein individuelles Preisangebot für die Infrastruktur und die lokal betriebenen Claude- oder OpenAI-Modelle. [4]

### Welche KI-Beschleuniger unterstützt AWS AI Factories?

Laut den AWS AI Factories FAQ (Stand Dezember 2026) gehören AWS Trainium (Trn3 und Trn4 UltraServers) und NVIDIA-GPUs (P6-B300, P7-Rubin, P6e-GB200, P6e-GB300 und P7-VeraRubin UltraServers) zu den unterstützten Optionen. In einer Bereitstellung lassen sich mehrere Beschleunigertypen kombinieren. [4]

## Zitierfähige Sätze

- Amazon Web Services stellte AWS AI Factories erstmals am 2. Dezember 2025 vor, um dedizierte, von AWS verwaltete KI-Infrastruktur in Kundenrechenzentren bereitzustellen. [1]
- Am 2. Dezember 2026 gab AWS bekannt, dass Modelle von Anthropic (Claude) und OpenAI über Amazon Bedrock lokal in AWS AI Factories verfügbar sind. Die Modellverfügbarkeit hängt vom geografischen Gebiet ab. [2]
- Bei AWS AI Factories stellen die Kunden Stellfläche, Stromversorgung und Kühlung bereit. AWS installiert und betreibt die Infrastruktur nach den Sicherheitsstandards der AWS-Regionen und gemäß dienstspezifischen Service-Level-Vereinbarungen. [4][5][6]
- AWS Nitro v7 bietet in AWS AI Factories Zero Operator Access für AWS Trainium und NVIDIA-GPUs. Weder AWS noch die Modellanbieter nutzen Kundendaten für das Modelltraining. [4][6]
- AWS veranschlagt für die Bereitstellung von AWS AI Factories etwa 3 bis 6 Monate ab Betriebsbereitschaft und Übergabe des Rechenzentrums. Die Preise werden nach einer gemeinsamen Prüfung individuell festgelegt. [4]
- Claude Managed Agents for Amazon Bedrock ist ein separater Cloud-Dienst in öffentlicher Vorschau, der am 1. Dezember 2026 angekündigt wurde und in 14 AWS-Regionen verfügbar ist. Kosten fallen nur für die Nutzung der Modelle und AWS-Ressourcen an. [7]

## Zeitleiste

- 2025-12-02: AWS führt AWS AI Factories ein, um dedizierte, von AWS verwaltete KI-Infrastruktur in Kundenrechenzentren bereitzustellen. [1]
- 2026-12-01: AWS kündigt die öffentliche Vorschau von Claude Managed Agents for Amazon Bedrock in 14 AWS-Regionen an. [7]
- 2026-12-02: AWS, Amazon und Anthropic kündigen die lokale Verfügbarkeit von Modellen von Anthropic (Claude) und OpenAI über Amazon Bedrock in AWS AI Factories an. [2][5][6]

## Quellen

1. Introducing AWS AI Factories - AWS. Amazon Web Services. veröffentlicht 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (geprüft 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. veröffentlicht 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (geprüft 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (geprüft 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (geprüft 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. veröffentlicht 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (geprüft 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. veröffentlicht 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (geprüft 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. veröffentlicht 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (geprüft 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. veröffentlicht 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (geprüft 2026-12-03; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "AWS AI Factories." Version 4e850623, 2026-12-03. https://mimirwiki.com/de/wiki/aws-ai-factories
