---
title: "Google Antigravity CLI"
subtitle: "Googles Kommandozeilenschnittstelle (`agy`) zum Delegieren von Softwareentwicklungsaufgaben an Programmieragenten mit Skills und MCP"
canonical_url: https://mimirwiki.com/de/wiki/google-antigravity-cli
language: de
page_class: entity
revision_sha256: caa25f8f9daceb104625a773628d765d3272984c3dbf1e25e56ef2daeaab053b
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/de/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/de/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/de/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  es: https://mimirwiki.com/es/wiki/google-antigravity-cli
  fr: https://mimirwiki.com/fr/wiki/google-antigravity-cli
  pt: https://mimirwiki.com/pt/wiki/google-antigravity-cli
  ru: https://mimirwiki.com/ru/wiki/google-antigravity-cli
  it: https://mimirwiki.com/it/wiki/google-antigravity-cli
  hi: https://mimirwiki.com/hi/wiki/google-antigravity-cli
  ar: https://mimirwiki.com/ar/wiki/google-antigravity-cli
---

# Google Antigravity CLI

> Antigravity CLI gehört ebenso wie die Google-Cloud-Integrationen zum Entwicklerökosystem von Google Antigravity. Die Schnittstelle unterstützt Programmieraufgaben im Terminal, benutzerdefinierte Skills und spezifikationsbasierte Abläufe für Agenten. Am 26. November 2026 meldete ein Nutzer im GitHub-Issue #1890, dass der Aufruf benutzerdefinierter Agenten mit `agy acp --agent` in v1.5.17 etwa viermal so viel Gemini-Kontingent verbrauche wie in v1.5.16. Ein Projektbetreuer bestätigte einen höheren Kontingentabzug für benutzerdefinierte Agenten. Ein fester Faktor für alle Konten und Modelle wurde bisher nicht veröffentlicht.

Google Antigravity CLI (`agy`) ist die Kommandozeilenschnittstelle von Googles Plattform Antigravity für Programmieragenten. Entwickler können damit strukturierte Abläufe für die Softwareentwicklung ausführen und wiederverwendbare Skills sowie Integrationen über das Model Context Protocol (MCP) direkt im Terminal nutzen.

**Auch bekannt als:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## Wichtige Fakten

- **Entwickler und Ökosystem:** Google (Plattform Google Antigravity und Google Cloud Codelabs) (Stand 2026-11-29) [7]
- **CLI-Programmdatei und Repository:** `agy` (`github.com/google-antigravity/antigravity-cli`) (Stand 2026-11-29) [1]
- **Zentrale Funktionen:** Programmieragenten im Terminal, wiederverwendbare Skills, spezifikationsbasierte Entwicklung (Spec-Driven Development) und Werkzeuge für das Model Context Protocol (MCP) (Stand 2026-11-29) [5]
- **Diskussion zum Kontingentverbrauch im November 2026:** GitHub-Issue #1890 (eröffnet am 26. November 2026) zum Kontingentverbrauch benutzerdefinierter Agenten in v1.5.17 im Vergleich zu v1.5.16 (Stand 2026-11-29) [1]

## Grunddaten

- **Produktname:** Google Antigravity CLI (`agy`) [1]
- **Entwickler:** Google [7]
- **Kategorie:** Kommandozeilenschnittstelle für KI-Programmieragenten [2]
- **Erweiterbarkeit:** Antigravity Skills, Model Context Protocol (MCP), benutzerdefinierte Agenten [4]
- **Offizielles Portal:** antigravity.google [7]

## Überblick und Rolle innerhalb der Plattform Google Antigravity

**Google Antigravity CLI** (`agy`) ist die Kommandozeilenschnittstelle der agentengestützten Entwicklungsplattform **Google Antigravity** (`antigravity.google`). Entwickler können damit Programmieraufgaben, Fehlersuche und Projektabläufe direkt über die Kommandozeile an KI-Agenten delegieren [2][3][7].

Google veröffentlicht offizielle **Google Codelabs**, die in die Nutzung der CLI einführen (*Accelerating Development with Antigravity CLI* und *Hands-on with Antigravity CLI*) und den Einstieg in die Nutzung von Antigravity auf Google Cloud erläutern (*Get Started with Antigravity on Google Cloud*) [2][3][6].

## Skills, MCP-Integration und spezifikationsbasierte Entwicklung

Die Google Codelabs beschreiben drei grundlegende Ansätze zur Organisation der Arbeit mit Antigravity CLI [4][5]: - **Antigravity Skills**: Wiederverwendbare Anweisungspakete, die Teams erstellen, damit Agenten in verschiedenen Repositorys einheitliche Verfahren, Konventionen und Prüfschritte einhalten [4]. - **Model Context Protocol (MCP)**: Strukturierte Schnittstellen, über die Agenten im Terminal mit externen Entwicklungswerkzeugen und Quellen für Kontextinformationen interagieren können [5]. - **Spezifikationsbasierte Entwicklung (Spec-Driven Development)**: Mehrstufige Arbeitsabläufe im Terminal, die Spezifikationen, Skills und MCP-Werkzeuge kombinieren, damit Agenten Aufgaben auf vorhersehbare Weise ausführen [5].

## Diskussion zum Kontingentverbrauch benutzerdefinierter Agenten im November 2026 (Issue #1890)

Am **26. November 2026** eröffnete ein Entwickler im Repository `google-antigravity/antigravity-cli` das **GitHub-Issue #1890** mit dem Titel `[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16` [1].

In der Diskussion im offiziellen Repository erklärte ein Projektbetreuer, dass für benutzerdefinierte Agenten, die mit `--agent` aufgerufen werden, ein höherer Kontingentabzug eingestellt ist als für Standardagenten [1]. Der gemeldete Faktor von **etwa vier** stammt aus dem Vergleich der Versionen `1.5.17` und `1.5.16` durch einen einzelnen Nutzer unter dessen Testbedingungen. Ein allgemeingültiger Faktor für alle Konten und Modelle wurde nicht offiziell veröffentlicht [1].

## Geltungsbereich und unbestätigte Einzelheiten der Kontingentregeln

Mit Stand vom 29. November 2026 bestätigt die Antwort des Projektbetreuers im GitHub-Issue #1890 einen höheren Kontingentabzug für benutzerdefinierte Agenten. Es gibt jedoch keine offizielle öffentliche Regelung, die einen festen Faktor für alle Konten und Modelle oder die genauen Grenzen der Regelung für die einzelnen Stufen festlegt. Auch ein Zeitplan für eine Überarbeitung der Kontingentabrechnung für benutzerdefinierte Agenten ist nicht öffentlich bekannt [1].

## Häufig gestellte Fragen

### Was ist Google Antigravity CLI?

Google Antigravity CLI (Befehl `agy`) ist Googles Kommandozeilenschnittstelle zum Delegieren von Softwareentwicklungsaufgaben an Antigravity-Programmieragenten im Terminal. Sie unterstützt wiederverwendbare Skills, MCP-Werkzeuge und Arbeitsabläufe mit Google Cloud. [2][4][5][6][7]

### Wie unterscheidet sich der Kontingentabzug für Standardagenten und benutzerdefinierte Agenten in Antigravity CLI?

Im am 26. November 2026 eröffneten GitHub-Issue #1890 erklärte ein Projektbetreuer, dass der Kontingentabzug bei benutzerdefinierten Agenten höher ist als bei Standardagenten. Ein Nutzer hatte zuvor in v1.5.17 einen etwa viermal so hohen Verbrauch des Gemini-Kontingents wie in v1.5.16 beobachtet. [1]

### Ist der etwa vierfache Kontingentverbrauch ein offiziell festgelegter Faktor für alle Nutzer von Antigravity CLI?

Nein. Der Faktor vier stammt aus der Fehlermeldung eines einzelnen Nutzers, der v1.5.17 und v1.5.16 unter seinen eigenen Testbedingungen verglich. Ein fester Faktor für alle Konten und Modelle wurde nicht offiziell veröffentlicht. [1]

### Welche offiziellen Anleitungen gibt es für den Einstieg in Antigravity CLI?

Google Codelabs bietet offizielle Anleitungen zu den Grundlagen von Antigravity CLI, zur praktischen Nutzung im Terminal, zum Erstellen von Antigravity Skills, zu spezifikationsbasierten Abläufen mit Skills und MCP sowie zum Einstieg auf Google Cloud. [2][3][4][5][6]

## Zitierfähige Sätze

- Google Antigravity CLI (`agy`) ist Googles Terminalwerkzeug für Programmieragenten. Es ist in offiziellen Google Codelabs und auf antigravity.google dokumentiert. [2][3][6][7]
- Mit Antigravity CLI lassen sich wiederverwendbare Skills erstellen und spezifikationsbasierte Arbeitsabläufe für Agenten ausführen, in die Werkzeuge über das Model Context Protocol (MCP) eingebunden sind. [4][5]
- Am 26. November 2026 wurde im GitHub-Issue #1890 im Repository google-antigravity/antigravity-cli gemeldet, dass `agy acp --agent <custom-agent>` in v1.5.17 pro Token etwa viermal so viel Gemini-Kontingent verbrauche wie in v1.5.16. [1]
- Ein Projektbetreuer erklärte in Issue #1890, dass für benutzerdefinierte Agenten ein höherer Kontingentabzug eingestellt ist. Ein fester Faktor für alle Konten und Modelle bleibt unbestätigt. [1]

## Zeitleiste

- 2026-11-26: Im Repository google-antigravity/antigravity-cli wird das GitHub-Issue #1890 eröffnet. Es meldet für benutzerdefinierte Agenten (`agy acp --agent`) einen höheren Verbrauch des Gemini-Kontingents in v1.5.17 als in v1.5.16. [1]

## Quellen

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). veröffentlicht 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (geprüft 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (geprüft 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (geprüft 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (geprüft 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (geprüft 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (geprüft 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (geprüft 2026-11-29; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Google Antigravity CLI." Version caa25f8f, 2026-11-29. https://mimirwiki.com/de/wiki/google-antigravity-cli
