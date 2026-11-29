---
title: "Microsoft Copilot"
subtitle: "Die generative KI-Assistenz von Microsoft für Verbraucher und Unternehmen, integriert in Windows, Microsoft 365 und Azure"
canonical_url: https://mimirwiki.com/de/wiki/microsoft-copilot
language: de
page_class: entity
revision_sha256: 9fe4403114ef0bbf371ccd988bcbe02ad4d8574f20cdeec10130bb4eeb0a959b
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/microsoft-copilot.md
  txt: https://mimirwiki.com/de/wiki/microsoft-copilot.txt
  json: https://mimirwiki.com/de/wiki/microsoft-copilot.json
  jsonld: https://mimirwiki.com/de/wiki/microsoft-copilot.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-copilot
  ko: https://mimirwiki.com/ko/wiki/microsoft-copilot
  ja: https://mimirwiki.com/ja/wiki/microsoft-copilot
  zh: https://mimirwiki.com/zh/wiki/microsoft-copilot
  es: https://mimirwiki.com/es/wiki/microsoft-copilot
  fr: https://mimirwiki.com/fr/wiki/microsoft-copilot
  pt: https://mimirwiki.com/pt/wiki/microsoft-copilot
  ru: https://mimirwiki.com/ru/wiki/microsoft-copilot
  it: https://mimirwiki.com/it/wiki/microsoft-copilot
  hi: https://mimirwiki.com/hi/wiki/microsoft-copilot
  ar: https://mimirwiki.com/ar/wiki/microsoft-copilot
---

# Microsoft Copilot

> Stand November 2026 umfasst Microsoft Copilot den kostenlosen, webgestützten Copilot Chat unter copilot.cloud.microsoft, kostenpflichtige Microsoft-365-Copilot-Lizenzen pro Sitz (Unternehmens-Add-on für 30 $ pro Nutzer und Monat; 18 bis 32 $ pro Nutzer und Monat für die Copilot-Business-Pakete für KMU), den Tarif Microsoft 365 E7 sowie nutzungsabhängig abgerechnete Copilot-Studio- und Cowork-Agenten. Ende 2026 erweiterte Microsoft seinen Modellkatalog über OpenAI hinaus und integrierte Anthropics Claude-Modelle als genehmigten Unterauftragsverarbeiter.

Microsoft Copilot ist die Vorzeigefamilie generativer künstlicher Intelligenz (KI) und Agentenplattformen der Microsoft Corporation. Sie umfasst Web- und mobile Oberflächen für Verbraucher, Windows 11, die Produktivitätssuiten von Microsoft 365 und Copilot Studio. Gestützt auf Frontier-Basismodelle von OpenAI und Anthropic sowie auf Organisationsdaten aus Microsoft Graph (Work IQ), bietet Copilot konversationelle Suche, die Synthese von Dokumenten und Code sowie mehrstufige, autonome Arbeitsabläufe in Unternehmen.

**Auch bekannt als:** Microsoft 365 Copilot, Copilot Chat, Copilot Studio, Bing Chat

## Wichtige Fakten

- **Entwickler:** Microsoft Corporation (SEC CIK 0000789019) [1]
- **Preis des Unternehmens-Add-ons:** 30 $ pro Nutzer und Monat (bei Jahresverpflichtung) (Stand 2026-11-23) [2]
- **Preise für KMU:** 18 $ pro Nutzer und Monat als Add-on; 23,50 bis 32 $ pro Nutzer und Monat im Paket mit Microsoft 365 Business (Stand 2026-11-23) [2]
- **Laufzeitgrenze für Agenten:** Maximale Dauer eines Durchlaufs: 90 Minuten; 200 Tool-Aufrufe pro Durchlauf in Copilot Studio (Stand 2026-11-23) [7]

## Grunddaten

- **Entwickler:** Microsoft Corporation [1]
- **Primärer Web-Endpunkt:** copilot.microsoft.com (Verbraucher) / copilot.cloud.microsoft (Arbeit und Schule) [4]
- **Grounding-Architektur:** Microsoft Graph / Work IQ und Bing-Webindex [4]
- **Anbieter der Basismodelle:** OpenAI (Azure OpenAI Service) und Anthropic (Claude als Unterauftragsverarbeiter) [5]
- **Unternehmenslizenzierung:** Microsoft 365 Copilot Add-on, Microsoft 365 E7, Microsoft Copilot Business [3]
- **Agentenplattform:** Microsoft Copilot Studio (Abrechnung nach Nutzung oder mit Nachrichtenpaketen) [7]
- **Datenschutz im Unternehmen:** Kommerzielle Prompts und Antworten sind vom Training der Basismodelle ausgeschlossen [6]
- **Umsatzkontext der Muttergesellschaft GJ 2026:** Gesamtumsatz von Microsoft im Geschäftsjahr 2026 laut Form 10-K: 331.839 Mio. $ (331,84 Mrd. $), Geschäftsjahr am 30. Juni 2026 endend [1]

## Überblick und Produktarchitektur

Microsoft Copilot ist die einheitliche Marke und technische Orchestrierungsebene für die generativen KI-Assistenten der Microsoft Corporation in Verbraucher-, Geschäfts- und Entwicklerumgebungen [1][4]. Ursprünglich 2023 als Bing Chat und Microsoft 365 Copilot eingeführt und erst später unter der Marke Microsoft Copilot zusammengeführt, kombiniert die Plattform große Sprachmodelle (LLMs) mit Web-Suchindizes, Telemetriedaten des Betriebssystems und organisatorischen Unternehmensgraphen [1][4].

Den architektonischen Kern des kommerziellen Angebots bildet **Work IQ** (früher als Microsoft-Graph-Grounding bezeichnet). Es verbindet Basismodelle mit E-Mails, Microsoft-Teams-Chats, SharePoint-Seiten, OneDrive-Dokumenten und Kalenderdaten eines Mandanten und erzwingt dabei bestehende rollenbasierte Zugriffskontrollen (RBAC) sowie Vertraulichkeitsbezeichnungen von Microsoft Purview [4][6]. Sendet ein angemeldeter Unternehmensnutzer eine Eingabe unter `copilot.cloud.microsoft` oder innerhalb einer Office-Anwendung, führt der Copilot-Orchestrator eine Vorverarbeitung und semantische Suche im Bereich von Microsoft Graph durch, auf den der Nutzer zugreifen darf. Anschließend ergänzt er die Eingabe um abgerufene Quellenangaben, leitet die Nutzlast an das gewählte LLM weiter und führt Prüfungen zu Compliance, Grounding und Responsible AI durch, bevor die Antwort gestreamt wird [4][6].

## Produkttarife, Microsoft 365 E7 und Preise

Microsoft gliedert Copilot in kostenlosen Verbraucherzugang, einen grundlegenden Chat für Unternehmen, vollwertige sitzbasierte Produktivitäts-Add-ons und nutzungsbasierte Agentenverwendung [2][3][4]:

| Tarif / Plan | Zielgruppe | Zentrale Funktionen | Preis (Stand Nov. 2026) |
| --- | --- | --- | --- |
| **Microsoft Copilot (Verbraucher)** | Einzelne Verbraucher | Webgestützter Chat, Bilderzeugung, Sprache, Windows- und mobile Apps | Kostenlos (mit kostenpflichtigem Tarif Copilot Pro) [4] |
| **Microsoft Copilot Chat** | Unternehmen und Bildungseinrichtungen mit Entra-ID-Konten | Webgestützter Chat mit Enterprise Data Protection (EDP), Copilot Pages, Agenten mit Abrechnung nach Nutzung | Im Lieferumfang geeigneter M365-Lizenzen enthalten; Agenten werden nach Nutzung abgerechnet [4] |
| **Microsoft Copilot Business** | KMU (bis zu 300 Nutzer) | Arbeitsbezogenes Copilot in Word, Excel, PowerPoint, Outlook, Teams | 18 $ pro Nutzer und Monat als Add-on; 23,50 bis 32 $ pro Nutzer und Monat im Paket mit M365 Business [2] |
| **Microsoft 365 Copilot (Enterprise)** | Unternehmensmandanten (Voraussetzung E3/E5) | Vollständiges Work-IQ-Grounding, eingebettete App-Funktionen, Nutzung von Copilot-Studio-Agenten inklusive | 30 $ pro Nutzer und Monat (bei Jahresverpflichtung) [2][3] |
| **Microsoft 365 E7** | Anspruchsvolle Unternehmensbereitstellungen | Umfassende Unternehmenssuite mit M365 E5, Microsoft 365 Copilot und erweiterten agentenbasierten Funktionen | Preise nach Unternehmensvereinbarung [3] |

Neben der Lizenzierung pro Sitz hat Microsoft nutzungsabhängige Modelle für spezialisierte autonome Arbeitsabläufe eingeführt, darunter **Copilot Cowork**, **Copilot Code** und **Copilot Autopilot**. Diese können nutzungsabhängig über ein verknüpftes Azure-Abonnement oder durch vorab erworbene Copilot-Credit-Pakete abgerechnet werden [3][5].

## Multi-Modell-Orchestrierung und Anthropic-Integration

Frühe Versionen von Microsoft Copilot stützten sich ausschließlich auf OpenAI-Modelle, die im Azure OpenAI Service gehostet wurden. In den Jahren 2025 und 2026 entwickelte sich Copilot jedoch zu einer Plattform mit mehreren Modellen [4][5]. Wie in den kommerziellen Dienstbeschreibungen und der Dokumentation auf Microsoft Learn festgehalten, integriert Microsoft eigene interne Modelle zusammen mit Frontier-Modellen von OpenAI und Anthropic [4][5].

Konkret hat Microsoft **Anthropic** als offiziellen Unterauftragsverarbeiter für Microsoft Online Services aufgenommen. Dadurch können Unternehmensadministratoren und Entwickler in Copilot Studio Anthropics Claude-Modelle für tiefes Schlussfolgern, Programmierung und mehrstufige Recherche in Microsoft 365 Copilot, Copilot Cowork und Copilot Studio aktivieren [5]. Bei Aufrufen von Anthropic-Modellen unterliegen Kundendaten weiterhin den kommerziellen Bedingungen von Microsoft und den Zusagen zu Enterprise Data Protection. Je nach regionaler Verfügbarkeit können Anfragen jedoch auf der verwalteten Infrastruktur von Anthropic verarbeitet werden, auf Grundlage der Datenschutzvereinbarungen mit dem Unterauftragsverarbeiter [5][6].

## Copilot Studio und Laufzeitkontingente für Agenten

Microsoft Copilot Studio dient als Low-Code- und Pro-Code-Entwicklungsumgebung für benutzerdefinierte deklarative Agenten, autonome Arbeitsabläufe und computernutzende Agenten, die direkt in Microsoft Copilot Chat und Microsoft Teams veröffentlicht werden [4][7]. Um unkontrollierte Ausführung zu verhindern und die Orchestrierung mehrerer Agenten zu steuern, erzwingt Microsoft strikte Laufzeitkontingente und betriebliche Grenzwerte für Copilot-Studio-Agenten [7]:

- **Maximale Dauer eines Durchlaufs**: Ein einzelner Orchestrierungsdurchlauf eines Agenten kann bis zu **90 Minuten** (5.400 Sekunden) laufen, bevor er abbricht [7].
- **Tool-Aufrufe pro Durchlauf**: Ein einzelner Durchlauf unterstützt bis zu **200 Tool-Aufrufe** über Konnektoren, Aktionen und Plugins hinweg [7].
- **Timeout für einzelne Tools und Konnektoren**: Synchrone Standardausführungen von Tools oder Konnektoren brechen nach **120 Sekunden** ab [7].
- **Timeout für Agenten-Flows und Workflows**: Eingebettete Power-Automate- bzw. Agenten-Workflows haben ein synchrones Ausführungslimit von **660 Sekunden** (11 Minuten) [7].
- **Verbundene und externe Agenten**: Aufrufe interner verbundener Copilot-Studio-Agenten können bis zu **5.400 Sekunden** (90 Minuten) laufen, während Aufrufe externer A2A- oder MCP-Agenten nach **300 Sekunden** (5 Minuten) abbrechen [7].
- **Gesprächskontext und Streaming**: Die Orchestrierung hält ein gleitendes Kontextfenster von **100 Nachrichten** pro Unterhaltung vor. Live-Streaming-Antworten in Microsoft Teams sind pro Stream-Segment auf **2 Minuten** begrenzt [7].

## Enterprise Data Protection und Governance

Für kommerzielle, staatliche und Bildungsorganisationen, deren Nutzer sich mit einem Microsoft-Entra-ID-Konto anmelden, wendet Microsoft **Enterprise Data Protection (EDP, Datenschutz für Unternehmen)** nach den Microsoft-Produktbedingungen und dem Data Protection Addendum (DPA) an [6]. Unter EDP sind Nutzereingaben, hochgeladene Dateien, Grounding-Daten aus Microsoft Graph und generierte Antworten pro Mandant logisch isoliert, bei Übertragung und Speicherung verschlüsselt und **werden niemals zum Training öffentlicher oder grundlegender Sprachmodelle verwendet** [6].

Copilot übernimmt bestehende Governance-Richtlinien von Microsoft Purview vollständig. Ist ein Dokument mit Rights Management Services (RMS) verschlüsselt oder trägt es eine Vertraulichkeitsbezeichnung, die das Extrahieren einschränkt, blockiert Copilot entweder die Zusammenfassung oder überträgt die einschränkende Bezeichnung und das Wasserzeichen direkt auf die generierte Ausgabe [6]. Administratoren können alle Prompt-Interaktionen, Tool-Aufrufe von Agenten und Quellenangaben über Microsoft Purview Audit, Communication Compliance und eDiscovery prüfen [6].

## Häufig gestellte Fragen

### Worin unterscheiden sich Microsoft Copilot Chat und Microsoft 365 Copilot?

Microsoft Copilot Chat ist der grundlegende, webgestützte Assistent. Er ist ohne zusätzliche Sitzkosten für berechtigte Microsoft-Entra-ID-Konten von Arbeit und Schule unter copilot.cloud.microsoft enthalten und bietet Enterprise Data Protection sowie Zugang zu Agenten mit Abrechnung nach Nutzung. Microsoft 365 Copilot (30 $ pro Nutzer und Monat für Unternehmen) ergänzt das Work-IQ-Grounding (Microsoft Graph) über E-Mails, Chats und Dateien eines Nutzers sowie die direkte Integration in Word, Excel, PowerPoint, Outlook und Teams. [2][4]

### Was kostet Microsoft Copilot Business für kleine und mittlere Unternehmen?

Für kleine und mittlere Unternehmen (bis zu 300 Sitze) ist Microsoft Copilot Business als eigenständiges Add-on für 18 $ pro Nutzer und Monat erhältlich. Alternativ ist es mit den Tarifen Microsoft 365 Business Basic, Standard oder Premium gebündelt, bei einer Jahresverpflichtung zu Aktionspreisen zwischen 23,50 und 32 $ pro Nutzer und Monat. [2]

### Verwendet Microsoft Copilot neben OpenAI auch Anthropics Claude-Modelle?

Ja. Microsoft betreibt Copilot auf einer Architektur mit mehreren Modellen und hat Anthropic als offiziellen Unterauftragsverarbeiter für Online Services benannt. Dadurch können Unternehmensmandanten Anthropics Claude-Modelle in Microsoft 365 Copilot, Copilot Studio und Copilot Cowork neben den Modellen von OpenAI und Microsoft nutzen. [4][5]

### Welche Ausführungs- und Tool-Aufruf-Limits gelten für Agenten in Microsoft Copilot Studio?

Stand Ende 2026 kann ein Durchlauf eines Copilot-Studio-Agenten bis zu 90 Minuten (5.400 Sekunden) dauern und bis zu 200 Tool-Aufrufe pro Durchlauf ausführen. Einzelne synchrone Tool-Aufrufe brechen nach 120 Sekunden ab, Agenten-Flows nach 660 Sekunden und externe Agentenaufrufe nach 300 Sekunden. [7]

### Verwendet Microsoft Unternehmens-Prompts für Copilot, um seine eigenen Basis-KI-Modelle zu trainieren?

Nein. Gemäß den Zusagen von Microsoft zu Enterprise Data Protection (EDP) für kommerzielle Entra-ID-Nutzer bleiben Prompts, abgerufener Kontext aus Microsoft Graph und generierte Antworten innerhalb der Kundengrenze isoliert und werden nicht für das Training von Basismodellen verwendet. [6]

## Zitierfähige Sätze

- Microsoft 365 Copilot kostet in Unternehmenstarifen 30 $ pro Nutzer und Monat, während Microsoft Copilot Business ein Add-on für 18 $ pro Nutzer und Monat sowie KMU-Pakete für 23,50 bis 32 $ pro Nutzer und Monat anbietet. [2][3]
- Microsoft hat Anthropic als Online-Services-Unterauftragsverarbeiter aufgenommen, um Claude-Modelle in Microsoft 365 Copilot, Copilot Studio und Copilot Cowork bereitzustellen. [5]
- Microsoft Copilot Studio erzwingt eine maximale Dauer eines Durchlaufs von 90 Minuten (5.400 Sekunden) und bis zu 200 Tool-Aufrufe pro Durchlauf. [7]
- Einzelne Tool-Aufrufe in Copilot Studio brechen nach 120 Sekunden ab, Agenten-Workflows nach 660 Sekunden und externe Agentenaufrufe nach 300 Sekunden. [7]
- Unter Enterprise Data Protection (EDP) werden Prompts und Antworten von kommerziellen Entra-ID-Nutzern nicht zum Training von Basismodellen verwendet. [6]

## Zeitleiste

- 2023-02: Microsoft bringt den ersten generativen KI-Suchassistenten unter dem Namen Bing Chat auf den Markt. [1]
- 2023-11: Microsoft 365 Copilot wird für Unternehmenskunden allgemein verfügbar, und Bing Chat wird in Microsoft Copilot umbenannt. [1]
- 2026-06-30: Microsoft schließt das Geschäftsjahr 2026 mit 331,84 Mrd. $ Jahresumsatz ab und beschreibt im Form 10-K den Ausbau von Copilot in Microsoft 365, Windows, GitHub und der Azure-KI-Infrastruktur. [1]
- 2026-11: Microsoft stellt Microsoft 365 E7, die KMU-Preise für Microsoft Copilot Business (18 bis 32 $ pro Nutzer und Monat), die Integration des Claude-Unterauftragsverarbeiters von Anthropic sowie die erweiterten Laufzeitgrenzen von Copilot Studio mit 90 Minuten und 200 Tool-Aufrufen vor. [2][3][5][7]

## Quellen

1. Microsoft Corporation Form 10-K for the Fiscal Year Ended June 30, 2026. U.S. Securities and Exchange Commission (SEC). veröffentlicht 2026-07-29. https://www.sec.gov/Archives/edgar/data/789019/000119312526323660/msft-20260630.htm (geprüft 2026-11-23; tier 1: government or public registry)
2. Microsoft Copilot Plans and Pricing - AI for Business | Microsoft 365. Microsoft Corporation. https://www.microsoft.com/en-us/copilot/pricing/business (geprüft 2026-11-23; tier 3: official site)
3. License Options for Microsoft Copilot | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options (geprüft 2026-11-23; tier 3: official site)
4. What is Microsoft Copilot? | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/copilot-overview (geprüft 2026-11-23; tier 3: official site)
5. Claude models from Anthropic in Microsoft Online Services | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor (geprüft 2026-11-23; tier 3: official site)
6. Enterprise data protection in Microsoft Copilot and Microsoft Copilot Chat | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/enterprise-data-protection (geprüft 2026-11-23; tier 3: official site)
7. Agent runtime limits - Microsoft Copilot Studio | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/runtime-limits (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Microsoft Copilot." Version 9fe44031, 2026-11-23. https://mimirwiki.com/de/wiki/microsoft-copilot
