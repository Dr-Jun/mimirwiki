---
title: "Pydantic Pax"
subtitle: "Plugin-first Terminal-Coding-Agent auf Basis des Beta-SDKs Pydantic AI Harness, veröffentlicht vom Pydantic-Team am 25. November 2026"
canonical_url: https://mimirwiki.com/de/wiki/pydantic-pax
language: de
page_class: entity
revision_sha256: e18197bd367fad3d4738f704b3e127f82bd96cdc0f2d2224244295d2969fc100
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/de/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/de/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/de/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  es: https://mimirwiki.com/es/wiki/pydantic-pax
  fr: https://mimirwiki.com/fr/wiki/pydantic-pax
  pt: https://mimirwiki.com/pt/wiki/pydantic-pax
  ru: https://mimirwiki.com/ru/wiki/pydantic-pax
  it: https://mimirwiki.com/it/wiki/pydantic-pax
  hi: https://mimirwiki.com/hi/wiki/pydantic-pax
  ar: https://mimirwiki.com/ar/wiki/pydantic-pax
---

# Pydantic Pax

> Pydantic Pax (pydantic-ai-pax) ist der offizielle Terminal-Coding-Agent auf Basis des Beta-SDKs Pydantic AI Harness, veröffentlicht vom Pydantic-Team am 25. November 2026. Die modulare, plugin-first ausgerichtete Architektur umfasst das Standard-Fähigkeitspaket Coder mit Werkzeugen für den Arbeitsbereich in Sandboxes und unterstützt eigene Pydantic-AI-Agenten, MCP-Server, Logfire-Tracing und wechselbare Modellanbieter.

Pydantic Pax (verteilt als Python-Paket pydantic-ai-pax) ist der offizielle Terminal-Coding-Agent des Pydantic-Teams auf Basis des Beta-SDKs Pydantic AI Harness (pydantic-ai-harness), angekündigt am 25. November 2026. Pax setzt auf eine modulare, plugin-first ausgerichtete Terminal-Benutzeroberfläche (TUI). Es lädt standardmäßig das Fähigkeitspaket (Capability-Bundle) Coder für die lokale Dateibearbeitung, Suche, Shell-Befehle und die Verwaltung des Arbeitsbereichs. Sandboxes, Integrationen über das Model Context Protocol (MCP) und Logfire-Tracing sind als ein- und ausschaltbare Plugins umgesetzt. Entwickler können über das Flag --agent auch eigene Pydantic-AI-Agenten einbinden, während der Sitzung zwischen allen von Pydantic AI unterstützten Modellanbietern wechseln und Terminal-Sitzungen speichern, fortsetzen oder verzweigen.

**Auch bekannt als:** Pax, pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## Wichtige Fakten

- **Release date and SDK status:** Announced November 25, 2026; underlying Pydantic AI Harness SDK released in beta (Stand 2026-11-25) [1]
- **Architecture and capability library:** Plugin-first terminal UI built on pydantic-ai-harness (>100 composable capabilities) (Stand 2026-11-25) [3]
- **Workspace and plugin controls:** Coder bundle (file/grep/shell), local or cloud sandboxes (e.g., E2B, Modal), MCP, Logfire toggled via /plugins (Stand 2026-11-25) [2]
- **Installation requirement:** Python 3.11+ via uvx pydantic-ai-pax or uv tool install pydantic-ai-pax (Stand 2026-11-28) [7]

## Grunddaten

- **Entwickler:** Pydantic-Team [1]
- **Erstveröffentlichung:** 25. November 2026 (zusammen mit dem Beta-SDK Pydantic AI Harness) [1]
- **Pakete:** pydantic-ai-pax (Terminal-Agent), pydantic-ai-harness (SDK) [5]
- **Laufzeitvoraussetzung:** Python 3.11 oder neuer [7]
- **Erweiterbarkeit:** Modulares System /plugins und Flag --agent für eigene Pydantic-AI-Agenten [2]
- **Unterstützte Sandboxes und Tracing:** Lokale und Cloud-Sandboxes (E2B, Modal), MCP-Server, Pydantic Logfire [3]

## Funktionsweise von Pax: Arbeitsbereich und Plugin-System

Anstatt eine feste Coding-Schleife fest zu codieren, legt Pax eine Terminal-Benutzeroberfläche über das SDK Pydantic AI Harness (pydantic-ai-harness). Dieses stellt mehr als 100 modulare Fähigkeiten bereit, darunter Datei- und Shell-Werkzeuge, Speicher, Sub-Agenten, Guardrails, Modell-Fallbacks sowie lokale und Cloud-Sandboxes wie E2B und Modal.[1][3][4] Innerhalb von Pax wird jeder größere Teilbereich als Plugin verwaltet, das Nutzer über das Menü /plugins zur Laufzeit ein- und ausschalten oder austauschen können.[2][6][7]

| Ebene | Komponente | Betriebsverhalten |
| --- | --- | --- |
| Standard-Arbeitsbereich für Coding | Coder-Fähigkeitspaket (Capability-Bundle) | Stellt Dateibearbeitung, Grep-Suche, Shell-Ausführung und Kontextverwaltung für lokale Repositories bereit[4] |
| Plugin-System (/plugins) | Coder, Sandboxes, MCP-Integrationen, Logfire-Tracing | Modulare Plugins, die zur Laufzeit aktiviert oder deaktiviert werden können; das Deaktivieren von Coder macht Pax zu einem reinen Chat-Client[2][7] |
| Einbindung eigener Agenten | Flag --agent (z. B. module:agent) | Ersetzt den standardmäßigen Coding-Agenten durch einen eigenen Pydantic-AI-Agenten in derselben Terminal-Oberfläche[1][2] |

## Moduswechsel und Sitzungsverwaltung

Da Pax direkt auf Pydantic AI aufbaut, funktioniert es mit jedem vom Framework unterstützten Modellanbieter. Modelle lassen sich während einer Unterhaltung wechseln, und bei Ratenbegrenzungen können Ersatzkonten konfiguriert werden.[2] Terminal-Sitzungen werden automatisch gespeichert, sodass Entwickler frühere Arbeit fortsetzen, Unterhaltungen in den Hintergrund verzweigen, Prompts zurücksetzen oder bestehende Sitzungen aus Werkzeugen wie Claude Code und Codex importieren können.[2]

## Installation über uv und Hinweis zur Benennung unter macOS

Pax erfordert Python 3.11 oder neuer. Es lässt sich ohne dauerhafte Installation mit uvx pydantic-ai-pax starten oder global mit uv tool install pydantic-ai-pax installieren.[5][7] Die Dokumentation und Entwicklerleitfäden weisen darauf hin, dass macOS ein nicht verwandtes, integriertes Archivierungswerkzeug unter /bin/pax enthält. macOS-Nutzer sollten pydantic-ai-pax deshalb direkt aufrufen oder die Reihenfolge im PATH prüfen.[7]

## Ungeprüfte Stabilität und Benchmark-Genauigkeit zum Stand November 2026

Stand 28. November 2026 wurden die endgültige Kompatibilität der API nach der Beta-Phase des Pydantic AI Harness SDK sowie unabhängige Benchmarks zur Genauigkeit von Pax bei realen Coding-Aufgaben noch nicht überprüft, da das SDK sich in der Beta-Phase befindet.[1][6]

## Häufig gestellte Fragen

### Wie funktionieren Arbeitsbereiche und Plugins in Pydantic Pax?

Pax läuft auf dem SDK Pydantic AI Harness. Die standardmäßigen Coder-Werkzeuge für den Arbeitsbereich (Dateibearbeitung, Grep, Shell), Sandboxes (etwa E2B oder Modal), MCP-Server und Logfire-Tracing werden als modulare Plugins behandelt, die über das Menü /plugins ein- und ausgeschaltet werden können. [2][3][4][7]

### Können Entwickler eigene Pydantic-AI-Agenten in Pax ausführen?

Ja. Mit dem Flag --agent (etwa --agent my_module:agent) wird ein eigener Pydantic-AI-Agent direkt in die Terminal-Oberfläche von Pax geladen, anstelle des standardmäßigen Coder-Plugins. [1][2]

### Welche Beziehung besteht zwischen Pax und Pydantic AI Harness?

Pydantic AI Harness (pydantic-ai-harness) ist das Beta-SDK für Fähigkeiten und Agenten-Infrastruktur mit mehr als 100 Bausteinen. Pax (pydantic-ai-pax) ist der offizielle Terminal-Coding-Agent, der auf diesem SDK aufbaut. [1][3][5]

### Wie installiert oder startet man Pydantic Pax?

Mit Python 3.11 oder neuer und uv lässt sich Pax direkt mit uvx pydantic-ai-pax starten oder mit uv tool install pydantic-ai-pax installieren. Unter macOS vermeidet der Befehl pydantic-ai-pax den Konflikt mit /bin/pax. [7]

## Zitierfähige Sätze

- Am 25. November 2026 veröffentlichte das Pydantic-Team Pax (pydantic-ai-pax), einen Terminal-Coding-Agenten auf Basis des Beta-SDKs Pydantic AI Harness (pydantic-ai-harness). [1][5][6]
- Pydantic AI Harness stellt mehr als 100 modulare Fähigkeiten bereit, darunter das Coder-Paket, Speicher, Sub-Agenten, Guardrails sowie lokale und Cloud-Sandboxes (E2B, Modal). [3][4]
- Pax verwaltet Coder, Sandboxes, MCP-Integrationen und Logfire-Tracing als Plugins, die zur Laufzeit über /plugins ein- und ausgeschaltet werden können, und unterstützt eigene Pydantic-AI-Agenten über --agent. [1][2][7]
- Stand 28. November 2026 sind die Kompatibilität mit dem stabilen SDK nach der Beta-Phase und unabhängige Benchmarks zur Genauigkeit bei realen Aufgaben für Pax noch nicht überprüft. [1][6]

## Zeitleiste

- 2026-11-25: Das Pydantic-Team kündigt Pax (pydantic-ai-pax) an und veröffentlicht das Beta-SDK Pydantic AI Harness. [1][6]

## Quellen

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. veröffentlicht 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (geprüft 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (geprüft 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (geprüft 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (geprüft 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (geprüft 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. veröffentlicht 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (geprüft 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. veröffentlicht 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (geprüft 2026-11-28; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Pydantic Pax." Version e18197bd, 2026-11-28. https://mimirwiki.com/de/wiki/pydantic-pax
