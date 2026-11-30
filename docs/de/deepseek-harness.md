---
title: "DeepSeek Harness"
subtitle: "Open-Source-Laufzeitumgebung für KI-Agenten auf Plugin-Basis, entwickelt von DeepSeek AI, mit experimentellen Messaging-Anbindungen"
canonical_url: https://mimirwiki.com/de/wiki/deepseek-harness
language: de
page_class: entity
revision_sha256: f4b7cc8a7a1ecafcb77156aa002c9eb5e4dc74483398681862cb3ad1d9a05681
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/de/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/de/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/de/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  es: https://mimirwiki.com/es/wiki/deepseek-harness
  fr: https://mimirwiki.com/fr/wiki/deepseek-harness
  pt: https://mimirwiki.com/pt/wiki/deepseek-harness
  ru: https://mimirwiki.com/ru/wiki/deepseek-harness
  it: https://mimirwiki.com/it/wiki/deepseek-harness
  hi: https://mimirwiki.com/hi/wiki/deepseek-harness
  ar: https://mimirwiki.com/ar/wiki/deepseek-harness
---

# DeepSeek Harness

> DeepSeek Harness (dsh) ist eine Plugin-basierte Open-Source-Laufzeitumgebung für KI-Agenten von DeepSeek AI, die auf Cordis basiert und als Entwicklervorschau verfügbar ist. Die Vorabversion dsh-v0.2.3-alpha.3 vom 28. November 2026 führte experimentelle Instant-Messaging-Pakete (@deepseek-ai/dsh-im und @deepseek-ai/dsh-im-bundle für Feishu/Lark und QQ), die Verwaltung von MCP-Anbindungen und Sprach-Plugins ein.

DeepSeek Harness (`dsh`) ist eine von DeepSeek AI entwickelte Open-Source-Laufzeitumgebung zur Ausführung von KI-Agenten. Sie basiert auf Cordis und folgt einer Architektur, in der alle Komponenten als Plugins aufgebaut sind. Die Entwicklervorschau ist über npm (`npx @deepseek-ai/dsh web`) und GitHub verfügbar. Sie trennt das zugrunde liegende Sprachmodell von der Ausführung der Agentensitzungen, der Anbindung von Werkzeugen und den Benutzeroberflächen. Die am 28. November 2026 (UTC) veröffentlichte Vorabversion `dsh-v0.2.3-alpha.3` ergänzte experimentelle Instant-Messaging-Plugins (IM), Spracheingabe und Sprachsynthese, eine native Vorschau für Office-Dateien und einen Tab „Connectors“ für Server des Model Context Protocol (MCP).

**Auch bekannt als:** dsh, @deepseek-ai/dsh

## Wichtige Fakten

- **Entwickler:** DeepSeek AI [1]
- **Architektur:** Laufzeitumgebung auf Basis von Cordis, in der alle Komponenten als Plugins aufgebaut sind [1]
- **Neueste Vorabversion:** dsh-v0.2.3-alpha.3 (veröffentlicht am 28. November 2026 UTC) (Stand 2026-11-30) [2]
- **Entwicklungsstand:** Entwicklervorschau (Änderungen, die die Kompatibilität brechen, sind zu erwarten) (Stand 2026-11-30) [1]
- **Adresse der lokalen Weboberfläche (Standard):** http://127.0.0.1:3080 beim Start mit npx @deepseek-ai/dsh web (Stand 2026-11-30) [1]

## Grunddaten

- **Projektname:** DeepSeek Harness (dsh) [1]
- **Entwickler:** DeepSeek AI [1]
- **Plugin-Framework:** Cordis [1]
- **Laufzeitvoraussetzung:** Node.js (npm / pnpm) [1]
- **Tag der Vorabversion:** dsh-v0.2.3-alpha.3 (2026-11-28 UTC) [2]
- **Experimentelle IM-Pakete:** @deepseek-ai/dsh-im, @deepseek-ai/dsh-im-bundle [3]
- **Dokumentierte IM-Adapter:** Feishu/Lark (Einrichtung für den aktiven Betrieb), QQ (enthalten, standardmäßig deaktiviert) [4]

## Architektur von DeepSeek Harness und Trennung vom Sprachmodell

DeepSeek Harness (`dsh`) ist eine von DeepSeek AI entwickelte Open-Source-Laufzeitumgebung zur Ausführung von Agenten. Ihre Architektur basiert auf Cordis und behandelt alle Komponenten als Plugins.[1][6] Innerhalb eines KI-Systems sind die Aufgaben der Laufzeitumgebung vom Basismodell getrennt: DeepSeek Harness betreibt Agentensitzungen, verwaltet die Dateibäume der Arbeitsbereiche und Git-Worktrees, bindet externe Werkzeuge und Server des Model Context Protocol (MCP) an und stellt Sitzungsoberflächen wie die lokale Weboberfläche oder Desktop-Ansichten dar.[1][2]

Das Repository kennzeichnet DeepSeek Harness ausdrücklich als Entwicklervorschau, die sich rasch weiterentwickelt und bei der Änderungen die Kompatibilität brechen können.[1] Mit installiertem Node.js lässt sich die lokale Weboberfläche über `npx @deepseek-ai/dsh web` unter `http://127.0.0.1:3080` starten. Die Option `--no-open` verhindert, dass sich der Browser automatisch öffnet. Alternativ lässt sich die Anwendung mit `pnpm install`, `pnpm run build` und `pnpm dsh web` aus dem Quellcode erstellen und starten.[1]

## Funktionen der DeepSeek-Harness-Vorabversion v0.2.3-alpha.3

Die am 28. November 2026 (UTC) veröffentlichte Vorabversion `dsh-v0.2.3-alpha.3` (Commit `841f76d`) führte mehrere neue Plugins ein und erweiterte die Arbeitsabläufe.[2][5] Zu den wichtigsten Neuerungen laut Versionshinweisen zählen die Spracheingabe über die Spracherkennung in der DeepSeek-Cloud, ein experimentelles Plugin für die Sprachausgabe, das fertige Antworten des Assistenten mit der Sprachsynthese von DeepSeek vorliest, ein experimentelles Plugin für die native Vorschau von Office-Dateien auf dem Desktop und ein experimentelles Instant-Messaging-Plugin (IM), mit dem sich Agentenaufgaben in Gruppen- und Direktchats starten und die Antworten dort empfangen lassen.[2]

Dieselbe Version ergänzte auf der Seite zur Plugin-Verwaltung den Tab „Connectors“. Dort lassen sich offizielle Anbindungen installieren sowie eigene MCP-Server konfigurieren und testen. Die Version erweiterte zudem die Eingabemöglichkeiten für Unteragenten um Modellwechsel und Bildanhänge, ermöglichte Staging und Commits in verknüpften Git-Worktrees und vereinheitlichte die Review-Funktionen für Pull Requests auf GitHub und Merge Requests auf GitLab.[2]

## Experimentelle IM-Pakete und Adapter von DeepSeek Harness

DeepSeek Harness teilt seine experimentellen Messaging-Komponenten beim Tag `dsh-v0.2.3-alpha.3` auf zwei dokumentierte Pakete auf: `@deepseek-ai/dsh-im` und `@deepseek-ai/dsh-im-bundle`.[3][4] `@deepseek-ai/dsh-im` ist ein plattformunabhängiger IM-Host. Er lässt Chats anhand von Regeln zu, speichert zugelassene Nachrichten mit einer eigenen Sequenznummerierung pro Chat und leitet sie über die Verarbeitungskette `im/message` an die von ihm betriebenen Agentensitzungen weiter. Er verwaltet dauerhaft gespeicherte Zustellungen im Posteingang sowie Bestätigungen für die Veröffentlichung ausgehender Nachrichten und stellt die Werkzeuge `im_*` bereit.[3]

`@deepseek-ai/dsh-im-bundle` bündelt diesen Host mit dem IM-Kern von Satori, den Adaptern für Feishu/Lark und QQ sowie Slash-Befehlen, die zugelassene Chats mit einer gemeinsamen persistenten Agentensitzung verbinden.[4] Laut Dokumentation gehört das Paket nicht zum Standardlieferumfang und muss ausdrücklich installiert werden. Es setzt eine Feishu-Anwendung und persistenten lokalen Speicher voraus. Listen zugelassener Absender und Schreibberechtigungen werden über einen Profil-Patch konfiguriert. Der enthaltene QQ-Adapter ist standardmäßig deaktiviert.[4]

## Funktionsumfang und unbestätigte Angaben zu DeepSeek Harness

Die in diesem Artikel beschriebenen Funktionen von DeepSeek Harness stützen sich auf das öffentliche GitHub-Repository, die Versionshinweise zu `dsh-v0.2.3-alpha.3`, die README-Dateien der experimentellen Pakete und die offizielle Produktseite von DeepSeek, die am 30. November 2026 überprüft wurde.[1][2][3][4][5][6] Unbestätigt bleiben der Zeitplan für die Stabilisierung bis zur allgemeinen Verfügbarkeit, die langfristige Pflege der Adapter für Messaging-Plattformen über den dokumentierten experimentellen Rahmen hinaus und unabhängige Ergebnisse zur Zuverlässigkeit im längerfristigen Produktivbetrieb.[1][4]

## Häufig gestellte Fragen

### Wie unterscheiden sich das KI-Modell, DeepSeek Harness und die experimentellen IM-Plugins?

Das KI-Modell erzeugt Schlussfolgerungen und Texte. DeepSeek Harness ist die auf Cordis basierende Laufzeitumgebung und verwaltet Agentensitzungen, Arbeitsbereiche und MCP-Werkzeuge. Die experimentellen IM-Pakete (@deepseek-ai/dsh-im und @deepseek-ai/dsh-im-bundle) verbinden zugelassene Chats mit den dort betriebenen Sitzungen. [1][2][3][4]

### Wie lässt sich DeepSeek Harness lokal ausführen?

Bei installiertem Node.js startet npx @deepseek-ai/dsh web die lokale Weboberfläche unter http://127.0.0.1:3080. Alternativ lässt sich das GitHub-Repository klonen und die Anwendung mit pnpm install, pnpm run build und pnpm dsh web erstellen und starten. [1]

### Welche Messaging-Plattformen sind für @deepseek-ai/dsh-im-bundle dokumentiert?

Beim Tag dsh-v0.2.3-alpha.3 enthält @deepseek-ai/dsh-im-bundle den IM-Kern von Satori mit Adaptern für Feishu/Lark und QQ. Feishu setzt eine Feishu-Anwendung und persistenten lokalen Speicher voraus. Der QQ-Adapter ist enthalten und standardmäßig deaktiviert. [4]

### Gilt DeepSeek Harness als stabil genug für den Produktivbetrieb?

Nein. Laut Repository befindet sich DeepSeek Harness in der Entwicklervorschau und wird rasch weiterentwickelt, wobei Änderungen die Kompatibilität brechen können. Das IM-Paket ist als experimentell gekennzeichnet und wird standardmäßig nicht installiert. [1][4]

## Zitierfähige Sätze

- DeepSeek Harness (dsh) ist eine Open-Source-Laufzeitumgebung für KI-Agenten, die DeepSeek AI auf Basis der Plugin-Architektur von Cordis entwickelt hat. [1]
- Der Befehl npx @deepseek-ai/dsh web startet die Weboberfläche von DeepSeek Harness standardmäßig unter http://127.0.0.1:3080. [1]
- Die Vorabversion dsh-v0.2.3-alpha.3 (28. November 2026 UTC) ergänzte experimentelles Instant Messaging, Spracheingabe, Sprachsynthese, eine Vorschau für Office-Dateien auf dem Desktop und einen Tab „Connectors“ für MCP-Server. [2]
- @deepseek-ai/dsh-im ist ein plattformunabhängiger IM-Host, der die regelbasierte Zulassung von Chats, die Speicherung von Sequenznummern pro Chat, dauerhaft gespeicherte Bestätigungen und die von ihm betriebenen Agentensitzungen verwaltet. [3]
- @deepseek-ai/dsh-im-bundle ist ein experimentelles Paket, das ausdrücklich installiert werden muss. Es bündelt den IM-Kern von Satori mit Adaptern für Feishu/Lark und QQ. Der QQ-Adapter ist standardmäßig deaktiviert. [4]

## Zeitleiste

- 2026-11-28: DeepSeek AI veröffentlicht die Vorabversion dsh-v0.2.3-alpha.3 mit experimentellen IM-Plugins, dem Tab „Connectors“ für MCP-Server, Sprachfunktionen und einer Vorschau für Office-Dateien. [2][5]

## Quellen

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (geprüft 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). veröffentlicht 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (geprüft 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (geprüft 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (geprüft 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (geprüft 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (geprüft 2026-11-30; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "DeepSeek Harness." Version f4b7cc8a, 2026-11-30. https://mimirwiki.com/de/wiki/deepseek-harness
