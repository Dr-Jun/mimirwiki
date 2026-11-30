---
title: "Model Context Protocol"
subtitle: "Offenes Protokoll zur Anbindung von KI-Anwendungen an externe Werkzeuge und Daten"
canonical_url: https://mimirwiki.com/de/wiki/model-context-protocol
language: de
page_class: anchor
revision_sha256: 6aa20b7809aaa64e7e44612a846534ed9ca225e770ac32b9db38f05ad2a88d19
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/model-context-protocol.md
  txt: https://mimirwiki.com/de/wiki/model-context-protocol.txt
  json: https://mimirwiki.com/de/wiki/model-context-protocol.json
  jsonld: https://mimirwiki.com/de/wiki/model-context-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/model-context-protocol
  ko: https://mimirwiki.com/ko/wiki/model-context-protocol
  ja: https://mimirwiki.com/ja/wiki/model-context-protocol
  zh: https://mimirwiki.com/zh/wiki/model-context-protocol
  es: https://mimirwiki.com/es/wiki/model-context-protocol
  fr: https://mimirwiki.com/fr/wiki/model-context-protocol
  pt: https://mimirwiki.com/pt/wiki/model-context-protocol
  ru: https://mimirwiki.com/ru/wiki/model-context-protocol
  it: https://mimirwiki.com/it/wiki/model-context-protocol
  hi: https://mimirwiki.com/hi/wiki/model-context-protocol
  ar: https://mimirwiki.com/ar/wiki/model-context-protocol
---

# Model Context Protocol

> Das Model Context Protocol (MCP) ist ein offenes Protokoll, über das KI-Anwendungen externe Werkzeuge und Datenquellen über eine einheitliche Schnittstelle anbinden. Es verwendet JSON-RPC 2.0 über stdio oder Streamable HTTP. Anthropic veröffentlichte MCP am 25. November 2024. Seit Dezember 2025 ist es bei der Agentic AI Foundation der Linux Foundation angesiedelt. Die aktuelle Version ist 2026-07-28.

Das Model Context Protocol (MCP) ist ein offenes Protokoll, das standardisiert, wie Anwendungen auf Basis großer Sprachmodelle auf externe Datenquellen und Werkzeuge zugreifen. MCP-Nachrichten folgen JSON-RPC 2.0 und werden zwischen Hosts, Clients und Servern über zwei Standardtransporte übertragen, stdio und Streamable HTTP. Anthropic veröffentlichte das Protokoll am 25. November 2024 als Open Source und brachte es laut einer Mitteilung vom 9. Dezember 2025 in die unter dem Dach der Linux Foundation gegründete Agentic AI Foundation ein. Mit Stand vom 21. November 2026 ist 2026-07-28 die aktuelle Protokollversion. Mit dieser Revision wurde das Protokoll zustandslos.

**Auch bekannt als:** MCP

## Wichtige Fakten

- **Erstveröffentlichung:** 25. November 2024 durch Anthropic [8]
- **Aktuelle Protokollversion:** 2026-07-28 (Stand 2026-11-21) [2]
- **Nachrichtenformat:** JSON-RPC 2.0 [1]
- **Standardtransporte:** stdio und Streamable HTTP [4]
- **Trägerstiftung:** Agentic AI Foundation (Linux Foundation), angekündigt am 9. Dezember 2025 [9]

## Grunddaten

- **Typ:** Offenes Protokoll zur Anbindung von LLM-Anwendungen an externe Datenquellen und Werkzeuge [1]
- **Ursprünglicher Entwickler:** Anthropic [8]
- **Erstveröffentlichung:** 25. November 2024 [8]
- **Aktuelle Version:** 2026-07-28 (Stand 2026-11-21) [2]
- **Versionsformat:** Datumszeichenfolge im Format YYYY-MM-DD [2]
- **Nachrichtenformat:** JSON-RPC 2.0, UTF-8-kodiert [4]
- **Standardtransporte:** stdio, Streamable HTTP [4]
- **Serverfunktionen:** Ressourcen, Prompts, Werkzeuge [1]
- **Autorisierung:** Optional, bei HTTP-basierten Transporten auf Basis von OAuth 2.1 [5]
- **Rechtsträger:** Model Context Protocol a Series of LF Projects, LLC [6]
- **Lizenz:** Apache License 2.0 (Code und Spezifikation), CC BY 4.0 (übrige Dokumentation) [6]
- **Offizielle SDKs:** TypeScript, Python, C#, Go, Rust, Ruby, Java, Swift, PHP, Kotlin (Stand 2026-11-21) [7]

## Was ist das Model Context Protocol?

Das Model Context Protocol (MCP) ist ein offenes Protokoll, das Anwendungen auf Basis großer Sprachmodelle (Large Language Models, LLMs) mit externen Datenquellen und Werkzeugen verbindet.[1] Die Spezifikation nennt drei Ziele. Sprachmodelle sollen Kontextinformationen erhalten, KI-Systeme sollen auf Werkzeuge und Funktionen zugreifen können, und Integrationen sowie Arbeitsabläufe sollen sich aus einzelnen Bausteinen zusammensetzen lassen.[1] Als Vorbild nennt die Spezifikation das [Language Server Protocol](https://mimirwiki.com/de/wiki/language-server-protocol). Dieses standardisierte die Unterstützung von Programmiersprachen über verschiedene Entwicklungswerkzeuge hinweg. MCP überträgt denselben Ansatz auf die Bereitstellung von Kontext und Werkzeugen für KI-Anwendungen.[1]

MCP unterscheidet drei Rollen. Der Host ist die LLM-Anwendung, die Verbindungen initiiert. Ein Client ist eine Komponente innerhalb des Hosts, die eine Verbindung herstellt. Ein Server ist ein Dienst, der Kontext und Funktionen bereitstellt.[1] Server können Ressourcen (Kontext und Daten), Prompts (Nachrichtenvorlagen und Arbeitsabläufe) sowie Werkzeuge (Funktionen, die ein Modell ausführen kann) anbieten. Clients können Elicitation unterstützen, sodass ein Server beim Nutzer weitere Informationen erfragen kann.[1]

[Anthropic](https://mimirwiki.com/de/wiki/anthropic) kündigte MCP am 25. November 2024 als Open-Source-Standard an. Die Veröffentlichung umfasste die Spezifikation und Software Development Kits (SDKs), die Unterstützung lokaler MCP-Server in den Desktop-Anwendungen von Claude sowie ein Open-Source-Repository mit MCP-Servern.[8] In der Ankündigung wurden David Soria Parra und Justin Spahr-Summers als Entwickler des Protokolls bei Anthropic genannt.[8]

## Nachrichtenformat und Architektur des Model Context Protocol

Das Model Context Protocol verwendet für jede Nachricht [JSON-RPC](https://mimirwiki.com/de/wiki/json-rpc) 2.0 und schreibt die Kodierung in UTF-8 vor.[1][4] Clients senden Anfragen und Benachrichtigungen. Server senden Antworten und Benachrichtigungen. In der aktuellen Revision sind JSON-RPC-Anfragen ausschließlich Clients und JSON-RPC-Antworten ausschließlich Servern vorbehalten.[4]

Seit der Revision 2026-07-28 ist MCP auf Protokollebene zustandslos. Der `initialize`-Handshake früherer Revisionen wurde entfernt. Jede Anfrage enthält nun die Protokollversion und die Fähigkeiten des Clients in einem `_meta`-Feld.[3] Server müssen die Methode `server/discover` implementieren, die ihre unterstützten Protokollversionen, ihre Fähigkeiten und ihre Identität meldet. Clients können diese Methode optional vorab aufrufen.[2][3]

Benötigt ein Server während eines Aufrufs zusätzliche Angaben von der Clientseite, gibt er ein mit `input_required` gekennzeichnetes Ergebnis zurück, in dem er die benötigten Informationen aufführt. Der Client sendet die ursprüngliche Anfrage erneut und fügt die Antworten bei. Die Spezifikation nennt dieses Verfahren Multi Round-Trip Requests (MRTR). Es ersetzt die vom Server initiierten Anfragen früherer Revisionen.[3] Asynchrone Änderungsbenachrichtigungen, etwa bei einer geänderten Werkzeugliste, werden über einen dauerhaft geöffneten Stream übertragen, den der Client mit einer `subscriptions/listen`-Anfrage öffnet.[3]

## Transporte und Autorisierung im Model Context Protocol

Das Model Context Protocol definiert zwei Standardtransporte, stdio und Streamable HTTP. Bei stdio startet der Client den Server als Unterprozess. Beide Seiten tauschen durch Zeilenumbrüche getrennte Nachrichten über die Standard-Ein- und -Ausgabe aus. Bei Streamable HTTP wird jede Nachricht als HTTP-POST-Anfrage an einen einzigen MCP-Endpunkt gesendet. Die Antwort besteht entweder aus einem einzelnen JSON-Objekt oder aus einem auf diese Anfrage beschränkten Stream von Server-Sent Events (SSE).[4] Die Protokollsemantik ist bei beiden Transporten identisch. Eigene Transporte sind zulässig, sofern sie das JSON-RPC-Nachrichtenformat, die Abläufe des Nachrichtenaustauschs und das Modell für anfragebezogene Metadaten beibehalten.[4]

Bei Streamable HTTP werden ausgewählte Metadaten auch in HTTP-Headern übermittelt, damit zwischengeschaltete Systeme Anfragen weiterleiten können, ohne deren Inhalt auswerten zu müssen.[4] Die Protokollversion steht im Header `MCP-Protocol-Version`. Revision 2026-07-28 schreibt für POST-Anfragen die Header `Mcp-Method` und `Mcp-Name` vor.[2][3]

Die Autorisierung ist bei MCP optional. Für HTTP-basierte Transporte baut die Spezifikation auf [OAuth](https://mimirwiki.com/de/wiki/oauth) 2.1 auf. Ein geschützter MCP-Server fungiert als OAuth-2.1-Ressourcenserver, der MCP-Client als OAuth-2.1-Client. Server müssen OAuth 2.0 Protected Resource Metadata (RFC 9728) veröffentlichen, damit Clients den Autorisierungsserver finden können.[5] Für Implementierungen mit stdio sieht die Spezifikation vor, Zugangsdaten aus der Prozessumgebung zu beziehen und das HTTP-basierte Autorisierungsverfahren nicht zu verwenden.[5]

## Versionen des Model Context Protocol und die Revision 2026-07-28

Die Versionen des Model Context Protocol sind Datumszeichenfolgen im Format `YYYY-MM-DD`. Jede Versionskennung bezeichnet das jüngste Datum, an dem Änderungen vorgenommen wurden, die mit früheren Versionen inkompatibel sind. Bei abwärtskompatiblen Änderungen bleibt die Kennung gleich.[2] Mit Stand vom 21. November 2026 ist 2026-07-28 die aktuelle Version.[2] Die Release-Übersicht des Spezifikations-Repositorys auf GitHub listet die Revisionen 2024-11-05, 2025-03-26, 2025-06-18, 2025-11-25 und 2026-07-28 auf.[10] Clients und Server können mehrere Versionen gleichzeitig unterstützen. Unterstützt ein Server die angeforderte Version nicht, gibt er einen `UnsupportedProtocolVersionError` zurück, der die von ihm unterstützten Versionen auflistet.[2]

In der Veröffentlichung zur Revision 2026-07-28 beschreiben die Maintainer den Wechsel von einem bidirektionalen, zustandsbehafteten Protokoll zu einem zustandslosen Anfrage-Antwort-Protokoll. Dadurch kann jede Serverinstanz hinter einem Lastverteiler jede Anfrage bearbeiten.[11] Das Änderungsprotokoll nennt die folgenden wesentlichen Änderungen.[3]

| Bereich | Änderung in Revision 2026-07-28 |
| --- | --- |
| Sitzungen | Sitzungen auf Protokollebene und der Header `Mcp-Session-Id` wurden entfernt |
| Handshake | Der `initialize`-Handshake wurde entfernt. Version und Fähigkeiten werden bei jeder Anfrage mitgesendet |
| Servererkennung | `server/discover` wurde eingeführt und ist für Server verpflichtend |
| Eingaben auf Anforderung des Servers | Multi Round-Trip Requests ersetzen vom Server initiierte Anfragen |
| Benachrichtigungen | `subscriptions/listen` ersetzt den HTTP-GET-Endpunkt und die Methoden zum Abonnieren von Ressourcen |
| Tasks | Aus dem experimentellen Kern in die Erweiterung `io.modelcontextprotocol/tasks` verschoben |
| Als veraltet gekennzeichnet | Roots, Sampling, Logging, der HTTP+SSE-Transport und OAuth Dynamic Client Registration |

Als veraltet gekennzeichnete Funktionen bleiben mindestens zwölf Monate in der Spezifikation, bevor sie entfernt werden dürfen. Für die beschleunigte Entfernung gilt eine Ausnahme mit einer Mindestfrist von 90 Tagen.[2] Am 11. November 2026 kündigten die Lead Maintainer einen halbjährlichen Veröffentlichungsrhythmus an. Neue Fassungen der Spezifikation sind in der Regel für den letzten Dienstag im März und September vorgesehen. Die nächste Veröffentlichung ist für den 30. März 2027 geplant und soll voraussichtlich die Versionskennung 2027-03-30 tragen.[12]

## Projektleitung und Lizenzierung des Model Context Protocol

Das Model Context Protocol ist bei der [Linux Foundation](https://mimirwiki.com/de/wiki/linux-foundation) angesiedelt. Am 9. Dezember 2025 kündigte die Linux Foundation die Gründung der [Agentic AI Foundation](https://mimirwiki.com/de/wiki/agentic-ai-foundation) (AAIF) an. Zu den drei eingebrachten Gründungsprojekten gehörten MCP von Anthropic, goose von Block und AGENTS.md von OpenAI.[9] Bei der Gründung waren Amazon Web Services, Anthropic, Block, Bloomberg, [Cloudflare](https://mimirwiki.com/de/wiki/cloudflare), Google, Microsoft und OpenAI Platinmitglieder der Stiftung.[9] Das Dokument zur Projektleitung nennt als rechtliche Bezeichnung des Projekts Model Context Protocol a Series of LF Projects, LLC.[6]

Die Zuständigkeit für technische Entscheidungen in MCP richtet sich nach der Hierarchie der Projektrollen. Contributors erfassen Issues und reichen Pull Requests ein. Maintainer betreuen Komponenten wie SDKs sowie Arbeitsgruppen. Core Maintainer leiten die Weiterentwicklung der Spezifikation, und die letzte Entscheidungsbefugnis liegt bei den Lead Maintainern.[6] Die Mitgliedschaft ist an Einzelpersonen gebunden. Für Unternehmen sind keine Sitze reserviert. Mit Stand vom 21. November 2026 führt die Seite zur Projektleitung David Soria Parra und Den Delimarsky als Lead Maintainer auf.[6] Änderungen an der Spezifikation werden als Specification Enhancement Proposals (SEPs) eingebracht.[6]

Beiträge zum Code und zur Spezifikation stehen unter der Apache License 2.0. Die übrige Dokumentation wird unter der Lizenz Creative Commons Attribution 4.0 International veröffentlicht.[6]

## SDKs, Verbreitung und Grenzen des Model Context Protocol

Das Projekt Model Context Protocol pflegt offizielle SDKs für zehn Programmiersprachen. Mit Stand vom 21. November 2026 stuft die SDK-Übersicht TypeScript, Python, C#, Go, Rust und Ruby als Tier 1, Java als Tier 2 und Swift, PHP und Kotlin als Tier 3 ein. Die Einstufung richtet sich nach dem Funktionsumfang, der Protokollunterstützung und dem Umfang der zugesagten Pflege.[7] Jedes SDK übernimmt neue Protokollrevisionen nach seinem eigenen Zeitplan. Am Tag der Veröffentlichung der Revision 2026-07-28 wurde sie bereits von den SDKs für TypeScript, Python, Go und C# unterstützt.[7][11]

Die veröffentlichten Zahlen zur Verbreitung von MCP stammen vom Projekt und seiner Trägerstiftung. Die Linux Foundation gab am 9. Dezember 2025 an, dass mehr als 10.000 MCP-Server veröffentlicht worden seien und Claude, Cursor, Microsoft Copilot, Gemini, VS Code und ChatGPT das Protokoll übernommen hätten.[9] Die Maintainer berichteten am 28. Juli 2026, dass die Tier-1-SDKs monatlich fast eine halbe Milliarde Mal heruntergeladen würden und die SDKs für TypeScript und Python jeweils insgesamt die Marke von einer Milliarde Downloads überschritten hätten.[11]

MCP ist eine Protokollspezifikation mit begrenzten Garantien. Laut Spezifikation kann das Protokoll die Einhaltung seiner Grundsätze zur Einwilligung und Sicherheit nicht selbst erzwingen. Sie fordert Hosts daher auf, vor jedem Werkzeugaufruf die ausdrückliche Einwilligung des Nutzers einzuholen und Werkzeugbeschreibungen nur dann als vertrauenswürdig zu behandeln, wenn sie von einem vertrauenswürdigen Server stammen.[1] Die Autorisierung ist optional. Erweiterungen wie Tasks und MCP Apps gehören nicht zum Kernprotokoll und müssen ausdrücklich aktiviert werden.[1][5] Die Zustandslosigkeit gilt auf Protokollebene. Benötigt ein Server einen Zustand über mehrere Aufrufe hinweg, kann er eine explizite Referenz (Handle) ausgeben, die bei einem weiteren Aufruf als gewöhnliches Werkzeugargument zurückgegeben wird.[3]

## Häufig gestellte Fragen

### Was ist die aktuelle Version des Model Context Protocol?

Mit Stand vom 21. November 2026 ist 2026-07-28 die aktuelle Protokollversion. Die Versionskennungen sind Datumszeichenfolgen im Format YYYY-MM-DD und ändern sich nur bei Änderungen, die mit früheren Versionen inkompatibel sind. [2]

### Wer ist für das Model Context Protocol verantwortlich?

Das Projekt ist unter der Bezeichnung Model Context Protocol a Series of LF Projects, LLC bei der Linux Foundation angesiedelt. Anthropic brachte es in die am 9. Dezember 2025 angekündigte Agentic AI Foundation ein. Technische Entscheidungen liegen bei einzelnen Maintainern. Die letzte Entscheidungsbefugnis haben die Lead Maintainer. [6][9]

### Welches Nachrichtenformat und welche Transporte verwendet das Model Context Protocol?

MCP-Nachrichten entsprechen JSON-RPC 2.0 und sind in UTF-8 kodiert. Die beiden Standardtransporte sind stdio, bei dem der Server als lokaler Unterprozess startet, und Streamable HTTP, bei dem jede Nachricht als HTTP-POST-Anfrage an einen einzigen Endpunkt gesendet wird. [1][4]

### Setzt das Model Context Protocol OAuth voraus?

Nein. Die Autorisierung ist bei MCP optional. Für die Autorisierung bei HTTP-basierten Transporten stützt sich die Spezifikation auf OAuth 2.1. Implementierungen mit stdio beziehen ihre Zugangsdaten aus der Prozessumgebung. [5]

### Was änderte sich mit der Revision 2026-07-28 des Model Context Protocol?

Die Revision entfernte den initialize-Handshake und Sitzungen auf Protokollebene. Damit ist jede Anfrage in sich vollständig. Die Methode server/discover und Multi Round-Trip Requests wurden eingeführt. Roots, Sampling und Logging wurden als veraltet gekennzeichnet. [3]

### Für welche Sprachen gibt es offizielle SDKs für das Model Context Protocol?

Mit Stand vom 21. November 2026 führt das Projekt offizielle SDKs für TypeScript, Python, C#, Go, Rust, Ruby, Java, Swift, PHP und Kotlin auf. Die ersten sechs sind als Tier 1 eingestuft. [7]

## Zitierfähige Sätze

- Das Model Context Protocol verwendet JSON-RPC-2.0-Nachrichten. [1]
- Mit Stand vom 21. November 2026 ist 2026-07-28 die aktuelle Version des Model Context Protocol. [2]
- Anthropic veröffentlichte das Model Context Protocol am 25. November 2024 als Open Source. [8]
- Die Linux Foundation gab am 9. Dezember 2025 bekannt, dass Anthropic das Model Context Protocol in die neu gegründete Agentic AI Foundation eingebracht hatte. [9]
- Das Model Context Protocol definiert zwei Standardtransporte, stdio und Streamable HTTP. [4]
- Die Revision 2026-07-28 des Model Context Protocol entfernte den initialize-Handshake und die Sitzungen auf Protokollebene. Dadurch wurde das Protokoll zustandslos. [3]
- Die Autorisierung ist im Model Context Protocol optional und basiert für HTTP-basierte Transporte auf OAuth 2.1. [5]
- Laut Ankündigung der Maintainer vom 11. November 2026 ist die nächste Veröffentlichung der Spezifikation des Model Context Protocol für den 30. März 2027 geplant. [12]

## Zeitleiste

- 2024-11-25: Anthropic veröffentlicht das Model Context Protocol als Open Source. [8]
- 2025-03-26: Revision 2025-03-26 erscheint. Ab dieser Revision gilt der HTTP+SSE-Transport als veraltet. [10][3]
- 2025-06-18: Revision 2025-06-18 erscheint. [10]
- 2025-11-25: Revision 2025-11-25 erscheint mit experimenteller Unterstützung für Tasks. [10][12]
- 2025-12-09: Die Linux Foundation kündigt die Agentic AI Foundation an. Anthropic bringt das Model Context Protocol in die Stiftung ein. [9]
- 2026-07-28: Revision 2026-07-28 erscheint und macht das Protokoll zustandslos. [11][3]
- 2026-11-11: Die Lead Maintainer kündigen einen halbjährlichen Veröffentlichungsrhythmus an und nennen den 30. März 2027 als geplanten Termin für die nächste Veröffentlichung. [12]

## Quellen

1. Specification - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28 (geprüft 2026-11-21; tier 3: official site)
2. Versioning - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/versioning (geprüft 2026-11-21; tier 3: official site)
3. Key Changes - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/changelog (geprüft 2026-11-21; tier 3: official site)
4. Overview - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/basic/transports (geprüft 2026-11-21; tier 3: official site)
5. Authorization - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization (geprüft 2026-11-21; tier 3: official site)
6. Governance and Stewardship - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/community/governance (geprüft 2026-11-21; tier 3: official site)
7. SDKs - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/docs/sdk (geprüft 2026-11-21; tier 3: official site)
8. Introducing the Model Context Protocol. Anthropic. veröffentlicht 2024-11-25. https://www.anthropic.com/news/model-context-protocol (geprüft 2026-11-21; tier 3: official site)
9. Linux Foundation Announces the Formation of the Agentic AI Foundation (AAIF), Anchored by New Project Contributions Including Model Context Protocol (MCP), goose and AGENTS.md. The Linux Foundation. veröffentlicht 2025-12-09. https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation (geprüft 2026-11-21; tier 3: official site)
10. Releases · modelcontextprotocol/modelcontextprotocol · GitHub. Model Context Protocol project (GitHub). https://github.com/modelcontextprotocol/modelcontextprotocol/releases (geprüft 2026-11-21; tier 3: official site)
11. The 2026-07-28 Specification. Model Context Protocol Blog. veröffentlicht 2026-07-28. https://blog.modelcontextprotocol.io/posts/2026-07-28/ (geprüft 2026-11-21; tier 3: official site)
12. A More Predictable Release Cycle for MCP. Model Context Protocol Blog. veröffentlicht 2026-11-11. https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/ (geprüft 2026-11-21; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Model Context Protocol." Version 6aa20b78, 2026-11-21. https://mimirwiki.com/de/wiki/model-context-protocol
