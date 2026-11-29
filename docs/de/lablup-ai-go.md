---
title: "Lablup AI:GO"
subtitle: "Lokale Desktop-KI-Anwendung von Lablup, die Open-Weight-Modelle und in einer Sandbox laufende Cowork-Dateiagenten direkt auf persönlichen PCs betreibt; am 27. November 2026 auf Version 2.0 aktualisiert"
canonical_url: https://mimirwiki.com/de/wiki/lablup-ai-go
language: de
page_class: entity
revision_sha256: 7cf4028402eaf2bdca040556fff1b8d3e30048735111b8bf01ed100d3db0a3ad
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/lablup-ai-go.md
  txt: https://mimirwiki.com/de/wiki/lablup-ai-go.txt
  json: https://mimirwiki.com/de/wiki/lablup-ai-go.json
  jsonld: https://mimirwiki.com/de/wiki/lablup-ai-go.jsonld
translations:
  en: https://mimirwiki.com/wiki/lablup-ai-go
  ko: https://mimirwiki.com/ko/wiki/lablup-ai-go
  ja: https://mimirwiki.com/ja/wiki/lablup-ai-go
  zh: https://mimirwiki.com/zh/wiki/lablup-ai-go
  es: https://mimirwiki.com/es/wiki/lablup-ai-go
  fr: https://mimirwiki.com/fr/wiki/lablup-ai-go
  pt: https://mimirwiki.com/pt/wiki/lablup-ai-go
  ru: https://mimirwiki.com/ru/wiki/lablup-ai-go
  it: https://mimirwiki.com/it/wiki/lablup-ai-go
  hi: https://mimirwiki.com/hi/wiki/lablup-ai-go
  ar: https://mimirwiki.com/ar/wiki/lablup-ai-go
---

# Lablup AI:GO

> Lablup AI:GO ist eine lokale Desktop-Anwendung des südkoreanischen KI-Infrastrukturunternehmens Lablup, die Open-Weight-KI-Modelle und autonome Agenten direkt auf persönlichen Computern ohne Cloud-Server ausführt. Die am 27. November 2026 als AI:GO 2.0 veröffentlichte Version führt Cowork für ordnerbezogene Dateioperationen ein, die durch eine Sandbox auf Basis von Microsoft Execution Containers (MXC) auf Betriebssystemebene geschützt sind, sowie Squad für Multi-Agenten-Workflows.

Lablup AI:GO (hervorgegangen aus Backend.AI:GO, das erstmals auf der CES 2026 vorgestellt wurde) ist eine lokale Desktop-Anwendung des südkoreanischen Unternehmens für KI-Infrastruktursoftware Lablup. Sie führt Open-Weight-Modelle für Sprachverarbeitung, Bildverständnis, Bildgenerierung und Spracherkennung direkt auf persönlichen Computern aus, ohne auf externe Cloud-Server angewiesen zu sein. Am 27. November 2026 als AI:GO 2.0 veröffentlicht, steht die Anwendung Privatpersonen und Teams kostenlos und ohne Anmeldung zum Download bereit; für Organisationen gibt es zusätzlich AI:GO Enterprise. Die Version führt Cowork ein, einen handlungsorientierten Agenten, der Dateien in vom Nutzer festgelegten Ordnern liest und bearbeitet, sowie Squad für Multi-Agenten-Teamworkflows. Um die Risiken der lokalen Ausführung zu begrenzen, integriert AI:GO 2.0 eine auf Microsoft Execution Containers (MXC) basierende Sandbox auf Betriebssystemebene, die unbefugten Zugriff auf Dateisystem und Netzwerk standardmäßig blockiert.

**Auch bekannt als:** AI:GO, AI:GO 2.0, Backend.AI:GO, 래블업 에이아이고

## Wichtige Fakten

- **Veröffentlichungsdatum von AI:GO 2.0:** 27. November 2026 (Nachfolger von Backend.AI:GO, das auf der CES 2026 vorgestellt wurde) (Stand 2026-11-27) [1]
- **Unterstützung lokaler Modelle:** Open-Weight-Modelle für Sprachverarbeitung, Bildverständnis, Bildgenerierung und Spracherkennung (z. B. Gemma, Qwen, GPT-OSS) mit Quantisierung (Stand 2026-11-27) [1]
- **Agenten- und Arbeitsbereichsfunktionen:** Cowork (ordnerbezogenes Lesen und Bearbeiten von Dateien) und Squad (rollenbasierte Zusammenarbeit mehrerer Agenten) (Stand 2026-11-27) [2]
- **Sicherheitsisolierung:** Sandbox auf Betriebssystemebene mit Microsoft Execution Containers (MXC), die Zugriffe auf Ordner außerhalb des Arbeitsbereichs und unbefugte Netzwerkzugriffe blockiert (Stand 2026-11-27) [4]

## Grunddaten

- **Entwickler:** Lablup Inc. (Südkorea) [1]
- **Kategorie:** Lokale KI-Desktop-Anwendung und Agent-Harness [1]
- **Hauptversion:** AI:GO 2.0 (27. November 2026; zuvor Backend.AI:GO auf der CES 2026) [1]
- **Zentrale Agentenfunktionen:** Cowork (Arbeitsbereich mit festgelegtem Ordner) und Squad (Multi-Agenten-Workflows) [2]
- **Sandbox-Architektur:** Sandbox auf Betriebssystemebene mit Microsoft Execution Containers (MXC) [4]
- **Editionen und Preise:** Kostenlos (keine Anmeldung erforderlich) für Privatpersonen und Teams; AI:GO Enterprise für Organisationen [6]

## Funktionsweise der lokalen Ausführung und ordnerbezogenen Cowork-Operationen

AI:GO 2.0 führt Open-Weight-KI-Modelle direkt auf dem persönlichen Computer des Nutzers aus, ohne Dateien an externe Cloud-APIs zu senden. Unterstützt werden quantisierte Modelle sowie Hardware-Geschwindigkeitsbenchmarks, damit Nutzer die Modellgröße an den Arbeitsspeicher ihres PCs anpassen können.[1][3][5] Laut der Cowork-Dokumentation und den Launch-Materialien von Lablup sind ordnerbezogene Agentenarbeiten in einer Sandbox auf Betriebssystemebene isoliert.[2][4]

| Fähigkeit | Ausführungsumgebung | Sicherheits- und Berechtigungsgrenze |
| --- | --- | --- |
| Lokale Open-Weight-Modelle | Führt Gemma-, Qwen- und GPT-OSS-Modelle sowie Modelle für Bildverständnis, Bildgenerierung und Sprachverarbeitung offline auf lokaler PC-Hardware aus | Kein Cloud-Konto oder Login erforderlich; bei lokalen Workflows bleiben die Daten auf dem Gerät[1][5] |
| Cowork (Agent für festgelegten Ordner) | Liest und ändert Dateien in einem vom Nutzer angehängten Arbeitsordner, etwa für die Stapelsortierung, Code-Refactoring und Analysen | Geschützt durch eine Microsoft-Execution-Containers-(MXC)-Sandbox, die Zugriffe außerhalb des Arbeitsbereichs und unbefugte Netzwerkaufrufe blockiert[2][4] |
| Squad (Multi-Agenten-Modus) | Koordiniert rollenspezialisierte lokale Agenten bei komplexen mehrstufigen Aufgaben | Sensible Aktionen wie Löschen oder externe Transaktionen erfordern die ausdrückliche Zustimmung des Nutzers[3][4] |

## Entwicklung von Backend.AI:GO (CES 2026) zu AI:GO 2.0

Lablup stellte sein Desktop-Produkt im Januar 2026 zunächst unter dem Namen Backend.AI:GO auf der CES 2026 vor und führte die Produktbezeichnung AI:GO mit der Version 2.0 am 27. November 2026 offiziell ein.[1][7] Version 2.0 erweitert die App von einem lokalen Chat mit einzelnen Anfragen zu einer auf Ausführung ausgelegten Desktop-Agentenumgebung, die Textchat, Bildgenerierung, Sprachtranskription, Echtzeit-Dokumentübersetzung, Cowork-Automatisierung von Arbeitsbereichen und Squad-Zusammenarbeit kombiniert.[3][5]

## Kostenlose Edition und AI:GO Enterprise

Lablup vertreibt AI:GO 2.0 kostenlos und ohne verpflichtende Anmeldung über seine offizielle Website für Privatnutzer und Teams.[1][6] Für Unternehmen und Forschungseinrichtungen bietet Lablup mit AI:GO Enterprise eine kommerzielle Edition an, die die zentrale Verteilung organisationsweiter Richtlinien sowie den Betrieb in abgeschotteten (Air-Gap-)Netzwerken unterstützt.[1][6]

## Nicht unabhängig verifizierte Benchmarks und Behandlung externer Verbindungen (Stand November 2026)

Stand 28. November 2026 wurden unabhängige plattformübergreifende Leistungsbenchmarks für bestimmte Hardwarekonfigurationen und Modelle sowie detaillierte Datenflüsse bei aktivierten optionalen externen Verbindungen noch nicht unabhängig verifiziert.[1][2]

## Häufig gestellte Fragen

### In welcher Umgebung können Lablup AI:GO lokale Modelle und ordnerbezogene Cowork-Aufgaben ausführen?

AI:GO 2.0 führt Open-Weight-Modelle lokal auf persönlichen PCs ohne Cloud-Server aus. Wenn ein Nutzer einen bestimmten Arbeitsordner an Cowork anhängt, liest und bearbeitet der Agent Dateien nur innerhalb dieses Ordners, und zwar in einer Sandbox auf Betriebssystemebene auf Basis von Microsoft Execution Containers (MXC). [1][2][4]

### Wie verhindert AI:GO 2.0, dass lokale KI-Agenten Systemdateien beschädigen?

AI:GO 2.0 integriert eine Sandbox auf Betriebssystemebene, die auf Microsoft Execution Containers (MXC) basiert. Sie blockiert standardmäßig den Zugriff außerhalb festgelegter Ordner und beschränkt unbefugte Netzwerkverbindungen, während sie für sensible Aktionen die Zustimmung des Nutzers verlangt. [4]

### Ist Lablup AI:GO 2.0 kostenlos nutzbar?

Ja. Privatpersonen und Teams können AI:GO 2.0 kostenlos und ohne Anmeldung herunterladen und nutzen. Organisationen, die Richtlinienverwaltung und den Betrieb in abgeschotteten Netzwerken benötigen, können die kommerzielle Edition AI:GO Enterprise verwenden. [1][6]

### Wie hängt AI:GO 2.0 mit Backend.AI:GO zusammen?

AI:GO 2.0 (veröffentlicht am 27. November 2026) ist der offizielle Nachfolger von Backend.AI:GO, das Lablup erstmals auf der CES 2026 als KI-Lösung für lokale Geräte präsentierte. [1][7]

## Zitierfähige Sätze

- Am 27. November 2026 hat Lablup AI:GO 2.0 offiziell veröffentlicht, den Nachfolger von Backend.AI:GO, das auf der CES 2026 vorgestellt wurde. [1][7]
- AI:GO 2.0 führt Open-Weight-Modelle für Sprachverarbeitung, Bildverständnis, Bildgenerierung und Spracherkennung lokal auf persönlichen PCs aus, ohne Cloud-Server oder verpflichtende Anmeldung. [1][5]
- AI:GO 2.0 führt Cowork für die Dateiverarbeitung in festgelegten Ordnern und Squad für Multi-Agenten-Workflows ein, die durch eine Sandbox auf Basis von Microsoft Execution Containers (MXC) auf Betriebssystemebene isoliert sind. [2][3][4]
- Neben der kostenlosen Edition bietet Lablup mit AI:GO Enterprise eine Lösung für die zentrale Richtlinienverteilung in Organisationen und den Betrieb in abgeschotteten Netzwerken. [1][6]

## Zeitleiste

- 2026-01: Lablup stellt auf der CES 2026 die lokale KI-Desktop-Lösung Backend.AI:GO vor. [7]
- 2026-11-27: Lablup veröffentlicht AI:GO 2.0 mit Cowork-Arbeitsbereichsagenten, dem Multi-Agenten-Modus Squad und der MXC-Sandbox. [1][3][4]

## Quellen

1. Lablup Launches AI:GO 2.0, a Local AI Agent Free from Cloud Costs and Security Concerns. Lablup. veröffentlicht 2026-11-27. https://www.lablup.com/press/2026-11-lablup-launches-ai-go-v2 (geprüft 2026-11-28; tier 3: official site)
2. Cowork Overview - AI:GO Manual. Lablup (Backend.AI:GO Documentation). https://go.backend.ai/en/manual/cowork/overview/ (geprüft 2026-11-28; tier 3: official site)
3. Lablup Launches Local AI App 'AI:GO 2.0' Running Agents on Personal PCs. ETNews. veröffentlicht 2026-11-27. https://www.etnews.com/20261127000331 (geprüft 2026-11-28; tier 2: academic or news)
4. Running AI on Personal PCs Without the Cloud: Lablup Releases 'AI:GO 2.0'. ZDNet Korea. veröffentlicht 2026-11-27. https://zdnet.co.kr/view/?no=20261127153208 (geprüft 2026-11-28; tier 2: academic or news)
5. Lablup Launches 'AI:GO 2.0' Running AI Agents on Personal PCs Without Cloud Dependency. AI Times Korea. veröffentlicht 2026-11-27. https://www.aitimes.kr/news/articleView.html?idxno=42914 (geprüft 2026-11-28; tier 2: academic or news)
6. Lablup Launches Cloud-Free Local AI Desktop App AI:GO 2.0. HelloT. veröffentlicht 2026-11-27. https://www.hellot.net/news/article.html?no=116716 (geprüft 2026-11-28; tier 2: academic or news)
7. Lablup Unveils On-Device Product 'Backend.AI:GO' at CES 2026. Maeil Business Newspaper (MK). veröffentlicht 2026-01. https://www.mk.co.kr/news/business/11923297 (geprüft 2026-11-28; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Lablup AI:GO." Version 7cf40284, 2026-11-28. https://mimirwiki.com/de/wiki/lablup-ai-go
