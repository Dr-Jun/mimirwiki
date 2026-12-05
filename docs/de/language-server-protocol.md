---
title: "Language Server Protocol (LSP)"
subtitle: "Offenes JSON-RPC-Protokoll zur Standardisierung der Kommunikation zwischen Code-Editoren und Sprachservern"
canonical_url: https://mimirwiki.com/de/wiki/language-server-protocol
language: de
page_class: concept
revision_sha256: c8eae3c7a61fc86336f76756eef5a79b99c01e3f7ed2b6789d27b7d950a88380
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/language-server-protocol.md
  txt: https://mimirwiki.com/de/wiki/language-server-protocol.txt
  json: https://mimirwiki.com/de/wiki/language-server-protocol.json
  jsonld: https://mimirwiki.com/de/wiki/language-server-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/language-server-protocol
  ko: https://mimirwiki.com/ko/wiki/language-server-protocol
  ja: https://mimirwiki.com/ja/wiki/language-server-protocol
  zh: https://mimirwiki.com/zh/wiki/language-server-protocol
  es: https://mimirwiki.com/es/wiki/language-server-protocol
  fr: https://mimirwiki.com/fr/wiki/language-server-protocol
  pt: https://mimirwiki.com/pt/wiki/language-server-protocol
  ru: https://mimirwiki.com/ru/wiki/language-server-protocol
  it: https://mimirwiki.com/it/wiki/language-server-protocol
  hi: https://mimirwiki.com/hi/wiki/language-server-protocol
  ar: https://mimirwiki.com/ar/wiki/language-server-protocol
---

# Language Server Protocol (LSP)

> Microsoft, Red Hat und Codenvy entwickelten das Language Server Protocol (LSP) 2016 auf Basis von JSON-RPC 2.0, um Werkzeuge für Programmiersprachen von einzelnen Code-Editoren und IDEs zu entkoppeln. Der Editor agiert als Client und handelt bei der Initialisierung den Funktionsumfang mit dem Sprachserver aus. Dieser läuft als eigenständiger Analyseprozess und kann, wie etwa clangd, von vielen Editoren genutzt werden. Version 3.18 vom 4. Juni 2026 ist die jüngste veröffentlichte Spezifikation.

Das Language Server Protocol (LSP) ist ein offener Kommunikationsstandard. Er legt fest, wie Code-Editoren und integrierte Entwicklungsumgebungen (IDEs) mit separaten Sprachservern kommunizieren, um Funktionen wie automatische Codevervollständigung, den Sprung zur Definition und die Suche nach Verweisen bereitzustellen.

**Auch bekannt als:** LSP, Language Server Protocol

## Wichtige Fakten

- **Erste Ankündigung:** 27. Juni 2016 (Microsoft, Red Hat, Codenvy) [6]
- **Nachrichtenformat:** JSON-RPC 2.0 [5]
- **Aktuelle Spezifikation:** Version 3.18 (4. Juni 2026) [1]
- **Vorherige Hauptfassung der Spezifikation:** Version 3.17.0 (10. Mai 2022) [2]
- **Ermittlung unterstützter Funktionen:** Aushandlung des Funktionsumfangs zwischen Client und Server bei der Initialisierung [3]
- **Beispiel für einen Sprachserver:** clangd (LLVM-Sprachserver für C und C++) [7]

## Grunddaten

- **Kategorie:** Protokoll für Entwicklungswerkzeuge [1]
- **Urheber:** Microsoft, Red Hat, Codenvy [6]
- **Kommunikationsgrundlage:** Anfragen, Antworten und Benachrichtigungen nach JSON-RPC 2.0 [5]
- **Aktuelle Version:** 3.18.0 (2026-06-04) [3]
- **Kernfunktionen:** Codevervollständigung, Kontextinformationen beim Überfahren mit der Maus, Sprung zur Definition, Suche nach Verweisen [4]
- **Offizielle Website:** microsoft.github.io/language-server-protocol [1]

## Zweck und Entkopplung von Client und Server

Vor dem Language Server Protocol (LSP) musste für jede Kombination aus M Editoren und N Programmiersprachen ein eigenes Plugin entwickelt werden, um Funktionen wie automatische Codevervollständigung, Diagnosen, den Sprung zur Definition und die Suche nach Symbolverweisen bereitzustellen.[4][6] Microsoft, Red Hat und Codenvy kündigten LSP am 27. Juni 2016 an. Das Protokoll reduzierte den Integrationsaufwand von M mal N Plugins auf M Clients und N Server.[6]

Bei LSP übernimmt der Editor oder die integrierte Entwicklungsumgebung (IDE) die Rolle eines schlanken Clients. Die syntaktische Analyse, die Typprüfung und die semantische Analyse laufen in einem separaten Sprachserverprozess, der in einer beliebigen Programmiersprache implementiert sein kann.[1][4]

## Nachrichtenaustausch über JSON-RPC 2.0 und Aushandlung des Funktionsumfangs

LSP verwendet strukturierte Nachrichten nach der Spezifikation von JSON-RPC 2.0. Dazu gehören Anfragen, Antworten und einseitige Benachrichtigungen, die über Datenströme wie die Standardein- und -ausgabe oder über Sockets übertragen werden.[3][5]

Da Editoren und Sprachserver unterschiedliche Funktionen implementieren, handeln sie den Funktionsumfang beim Verbindungsaufbau über die Anfrage `initialize` aus. Der Client gibt an, welche Benutzeroberflächen- und Protokollfunktionen er unterstützt. Der Server gibt in seiner Antwort genau an, welche sprachbezogenen Funktionen er bereitstellt, etwa Codevervollständigung, Formatierung oder semantische Tokens.[3][4]

## Entwicklung der Spezifikation (3.17 bis 3.18)

Microsoft pflegt die offizielle LSP-Spezifikation öffentlich auf GitHub Pages.[1] Version 3.17.0 wurde am 10. Mai 2022 im Änderungsprotokoll der Spezifikation veröffentlicht und diente mehrere Jahre als Referenzgrundlage für moderne Editoren und Sprachserver.[2]

Mit Stand vom 4. Dezember 2026 führt das offizielle LSP-Portal Version 3.18 als jüngste Spezifikation. Im Änderungsprotokoll ist Version 3.18.0 auf den 4. Juni 2026 datiert.[1][3] Die Website verweist außerdem auf verwandte Arbeiten am Language Server Index Format (LSIF), das vorab berechnete Ergebnisse der Codeanalyse verfügbar macht.[1]

## Implementierungen in der Praxis und Kompatibilität

Die Dokumentation zu Visual Studio Code beschreibt eine klare Trennung zwischen einer schlanken Editor-Erweiterung als Client und einem eigenständigen Sprachserverprozess.[4] Ein weit verbreitetes Beispiel ist clangd aus dem LLVM-Projekt. Der Sprachserver stellt jedem LSP-fähigen Editor Codevervollständigung, Compilerdiagnosen und Querverweise für C und C++ bereit.[7]

Da die LSP-Funktionen optional sind und sich zwischen den Protokollversionen weiterentwickeln, lässt sich der genaue Funktionsumfang den Versionshinweisen des jeweiligen Editor-Clients und Sprachservers entnehmen. Die Einhaltung des Protokolls allein gibt darüber keinen Aufschluss.[3][4]

## Häufig gestellte Fragen

### Warum lässt sich derselbe Sprachserver mit mehreren Editoren nutzen?

LSP standardisiert die Kommunikation zwischen einem Editor-Client und einem separaten Sprachserver über JSON-RPC 2.0. Dadurch kann jeder Editor mit einem LSP-Client mit jedem LSP-Sprachserver kommunizieren, ohne dass für jede Programmiersprache ein eigenes Editor-Plugin erforderlich ist. [1][4][5]

### Wie erfahren Editor und Sprachserver, welche Funktionen unterstützt werden?

Bei der Initialisierung tauschen Client und Server Objekte aus, in denen beide Seiten genau angeben, welche LSP-Funktionen sie implementieren. [3]

### Welche Version der LSP-Spezifikation ist die aktuelle?

Mit Stand vom 4. Dezember 2026 führt die offizielle LSP-Website von Microsoft Version 3.18 als jüngste Spezifikation. Version 3.18.0 ist auf den 4. Juni 2026 datiert. [1][3]

### Was ist ein Beispiel für einen weit verbreiteten LSP-Sprachserver?

clangd aus dem LLVM-Projekt ist ein bekannter Open-Source-Sprachserver, der LSP-kompatiblen Editoren Funktionen zur Codeanalyse für C und C++ bereitstellt. [7]

## Zitierfähige Sätze

- LSP trennt Code-Editoren (Clients) von Prozessen zur Sprachanalyse (Servern), die über Nachrichten nach JSON-RPC 2.0 kommunizieren. Dadurch kann ein Sprachserver mehrere Editoren bedienen. [1][4][5]
- Microsoft, Red Hat und Codenvy kündigten am 27. Juni 2016 öffentlich ihre Zusammenarbeit am Language Server Protocol an. [6]
- Bei der Initialisierung teilen sich LSP-Clients und -Server gegenseitig mit, welche sprachbezogenen Funktionen sie unterstützen. [3][4]
- Die offizielle LSP-Website führt Version 3.18 als jüngste Spezifikation. Auf Version 3.17.0 vom 10. Mai 2022 folgte Version 3.18.0 vom 4. Juni 2026. [1][2][3]

## Zeitleiste

- 2016-06-27: Microsoft, Red Hat und Codenvy kündigen das Language Server Protocol an, mit dem sich Werkzeuge für Programmiersprachen editorübergreifend nutzen lassen. [6]
- 2022-05-10: Die Veröffentlichung der LSP-Spezifikation 3.17.0 wird im offiziellen Änderungsprotokoll vermerkt. [2]
- 2026-06-04: Die veröffentlichte LSP-Spezifikation 3.18.0 wird als jüngste offizielle Version verzeichnet. [1][3]

## Quellen

1. Official page for Language Server Protocol. Microsoft (GitHub Pages). veröffentlicht 2026-06-04. https://microsoft.github.io/language-server-protocol/ (geprüft 2026-12-04; tier 3: official site)
2. Language Server Protocol Specification - 3.17. Microsoft. veröffentlicht 2022-05-10. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (geprüft 2026-12-04; tier 3: official site)
3. Language Server Protocol Specification - 3.18. Microsoft. veröffentlicht 2026-06-04. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/ (geprüft 2026-12-04; tier 3: official site)
4. Language Server Extension Guide. Visual Studio Code Documentation. veröffentlicht 2026-12-02. https://code.visualstudio.com/api/language-extensions/language-server-extension-guide (geprüft 2026-12-04; tier 3: official site)
5. JSON-RPC 2.0 Specification. JSON-RPC Working Group. veröffentlicht 2013-01-04. https://www.jsonrpc.org/specification (geprüft 2026-12-04; tier 2: academic or news)
6. A Common Protocol for Languages. Visual Studio Code Blog. veröffentlicht 2016-06-27. https://code.visualstudio.com/blogs/2016/06/27/common-language-protocol (geprüft 2026-12-04; tier 3: official site)
7. clangd - What is clangd?. LLVM Project. veröffentlicht 2026-01-01. https://clangd.llvm.org/ (geprüft 2026-12-04; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Language Server Protocol (LSP)." Version c8eae3c7, 2026-12-04. https://mimirwiki.com/de/wiki/language-server-protocol
