---
title: "OpenAI Codex"
subtitle: "KI-Agentensuite von OpenAI für die Softwareentwicklung in lokalen und cloudbasierten Umgebungen"
canonical_url: https://mimirwiki.com/de/wiki/openai-codex
language: de
page_class: entity
revision_sha256: 83fcc2c4b510b16b147f1e9078bd7725e1d34943e994a69981bd53a3e36d61e4
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/openai-codex.md
  txt: https://mimirwiki.com/de/wiki/openai-codex.txt
  json: https://mimirwiki.com/de/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/de/wiki/openai-codex.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-codex
  ko: https://mimirwiki.com/ko/wiki/openai-codex
  ja: https://mimirwiki.com/ja/wiki/openai-codex
  zh: https://mimirwiki.com/zh/wiki/openai-codex
  es: https://mimirwiki.com/es/wiki/openai-codex
  fr: https://mimirwiki.com/fr/wiki/openai-codex
  pt: https://mimirwiki.com/pt/wiki/openai-codex
  ru: https://mimirwiki.com/ru/wiki/openai-codex
  it: https://mimirwiki.com/it/wiki/openai-codex
  hi: https://mimirwiki.com/hi/wiki/openai-codex
  ar: https://mimirwiki.com/ar/wiki/openai-codex
---

# OpenAI Codex

> OpenAI Codex ist die KI-Agentensuite von OpenAI für die Softwareentwicklung. Sie umfasst die Codex CLI, die ChatGPT-Desktop-App, IDE-Workflows und die entfernten Arbeitsbereiche von Codex Cloud. Codex startete im Mai 2025 und ist seit Oktober 2025 allgemein verfügbar. Aufgaben zur Programmierung, Fehlersuche und Erstellung von Pull Requests lassen sich an isolierte Umgebungen delegieren. In der Cloud können laufende Anwendungen über Browser- und Desktopansichten ohne lokale Playwright-Installation getestet werden.

OpenAI Codex ist eine von OpenAI entwickelte Suite von KI-Agenten für die Softwareentwicklung. Sie kann Codebestände lesen und bearbeiten, Tests und Terminalbefehle ausführen und Pull Requests vorschlagen. Sie steht in lokalen Editoren, im Terminal und in entfernten Cloud-Arbeitsbereichen zur Verfügung. OpenAI Codex startete am 16. Mai 2025 als cloudbasierte Forschungsvorschau auf Basis von codex-1 und wurde am 6. Oktober 2025 mit Slack-Integration, dem Codex SDK und Werkzeugen zur Verwaltung von Arbeitsbereichen allgemein verfügbar. Im Modus für die Fernausführung, Codex Cloud, läuft jede Aufgabe in einem isolierten Cloud-Arbeitsbereich. Dieser unterstützt wiederverwendbare veröffentlichte Umgebungen, das Auschecken von Repositorys und die integrierten Funktionen Browser Use und Computer Use zum Testen laufender Web- und Desktopanwendungen. Stand Dezember 2026 unterstützt OpenAI Codex je nach Tarif und Arbeitsbereichseinstellungen neben GPT-6.2 Astra und GPT-6.2 Sol auch Modelle der Reihen GPT-6.1 und GPT-6.

**Auch bekannt als:** Codex, Codex Cloud, Codex CLI

## Wichtige Fakten

- **Start der Forschungsvorschau:** 2025-05-16 [1]
- **Allgemeine Verfügbarkeit:** 2025-10-06 [2]
- **Aktuelle Spitzenmodelle:** GPT-6.2 Astra und GPT-6.2 Sol (ab CLI-Version 0.166.0) (Stand 2026-12-03) [7]
- **Kontextfenster von GPT-6.1 Sol:** standardmäßig 500.000 Token (Stand 2026-12-03) [7]
- **Anwendungstests in der Cloud:** Integriertes Browser Use, Desktop-Seitenleiste, private HTTP-Vorschau (Stand 2026-12-03) [5]

## Grunddaten

- **Entwickler:** OpenAI [1]
- **Kategorie:** KI-Agent für die Softwareentwicklung [1]
- **Zugangswege und Schnittstellen:** Codex CLI, ChatGPT-Desktop-App, Codex Cloud (Web, Desktop und Mobilgeräte), Slack, SDK (Stand 2026-12-03) [2]
- **Repository-Hosting:** GitHub und GitLab (zusätzlich eine Standardumgebung ohne Repository) (Stand 2026-12-03) [3]
- **Unterstützte Modelle:** GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol/Terra, GPT-6 Sol/Luna (Stand 2026-12-03) [7]
- **Installationsbefehl für die CLI:** npm i -g @openai/codex [2]
- **Verwaltungsfunktionen für Enterprise:** Agent Security in der Admin Console und requirements.toml (Stand 2026-12-03) [5]

## Einführung und allgemeine Verfügbarkeit von OpenAI Codex

[OpenAI](https://mimirwiki.com/de/wiki/openai) stellte OpenAI Codex am 16. Mai 2025 als Forschungsvorschau eines cloudbasierten Agenten für die Softwareentwicklung in [ChatGPT](https://mimirwiki.com/de/wiki/chatgpt) vor.[1] Die erste Vorschau basierte auf `codex-1`, einer mittels bestärkenden Lernens (Reinforcement Learning) auf Programmieraufgaben abgestimmten Variante von OpenAI o3. Sie war zunächst für Nutzer von ChatGPT Pro, Business und Enterprise verfügbar. Am 3. Juni 2025 wurde der Zugang auf Nutzer von ChatGPT Plus ausgeweitet und ein optionaler Internetzugang während der Aufgabenausführung eingeführt.[1]

Am 6. Oktober 2025 gab OpenAI die allgemeine Verfügbarkeit von OpenAI Codex in Editoren, im Terminal (`@openai/codex`) und in der Cloud bekannt. Der Zugang erfolgt über das jeweilige ChatGPT-Konto.[2] Mit dieser Veröffentlichung kamen eine Slack-Integration zum Delegieren von Programmieraufgaben aus Kanälen oder Threads, das Codex SDK zur Einbindung des CLI-Agenten in eigene Workflows und Werkzeuge zur Verwaltung von Arbeitsbereichen hinzu. Dazu zählen Einstellungen für die Ausführungsumgebung, Überwachungsfunktionen und Analyse-Dashboards.[2]

## Lokale Arbeitsabläufe mit OpenAI Codex und Codex Cloud im Vergleich

OpenAI Codex unterscheidet zwischen lokalen Entwicklungsabläufen, etwa mit der Codex CLI oder der ChatGPT-Desktop-App auf dem eigenen Rechner, und **Codex Cloud**, das Programmieraufgaben in isolierten, entfernten Cloud-Arbeitsbereichen ausführt.[3][7] In Codex Cloud läuft jede Aufgabe in einem eigenen Arbeitsbereich weiter, auch wenn sich der Rechner des Nutzers im Ruhezustand befindet. Entwickler können Aufgaben daher über Web-, Desktop- oder Mobilanwendungen starten oder überprüfen.[3]

Codex Cloud kann in einer Standardumgebung ohne Repository arbeiten oder verknüpfte GitHub- und GitLab-Repositorys in wiederverwendbare veröffentlichte Umgebungen auschecken. Diese Umgebungen behalten Abhängigkeiten, Werkzeuge, Umgebungsvariablen und geheime Zugangsdaten für zugelassene HTTPS-Dienste bei.[3][4] Nachdem Codex Änderungen vorgenommen und Testsysteme, Linter oder Typprüfungen ausgeführt hat, zeigt es überprüfbare Terminalprotokolle und Dateidifferenzen an. Auf dieser Grundlage können Nutzer Überarbeitungen anfordern, Änderungen als Commit speichern oder Pull Requests öffnen.[1][3]

| Merkmal | Lokales Codex (CLI und Desktop-App) | Codex Cloud (entfernter Arbeitsbereich) |
| --- | --- | --- |
| Ausführungsort | Lokaler Rechner des Nutzers | Isolierter, entfernter Cloud-Arbeitsbereich pro Aufgabe |
| Fortlaufende Ausführung | Der lokale Rechner muss aktiv bleiben | Die Ausführung läuft weiter, wenn der lokale Rechner im Ruhezustand ist |
| Wiederverwendung der Umgebung | Verwendet das lokale Dateisystem und die installierten Werkzeuge | Wiederverwendbare veröffentlichte Umgebungen mit gespeichertem Zustand und geheimen Zugangsdaten für Netzwerkdienste |
| Überprüfung von Anwendungen | Lokaler Browser und Entwicklerwerkzeuge | Browser Use in der Cloud, Desktop-Seitenleiste für Computer Use, private HTTP-Vorschau |

## Browser, Desktop-Seitenleiste und Anwendungstests in OpenAI Codex Cloud

OpenAI Codex Cloud bietet die integrierten Funktionen **Browser Use** und **Computer Use**. Damit kann der Agent eine Webanwendung auf seinem Cloud-Rechner starten, eine URL wie `http://localhost:3000` öffnen, Bedienelemente der Seite verwenden und prüfen, ob der Zustand der Benutzeroberfläche beim Neuladen erhalten bleibt. Dafür ist keine Playwright-Installation erforderlich.[5] Am 1. Dezember 2026 hob OpenAI diese Werkzeuge zur Überprüfung von Browser- und Desktopanwendungen in der Cloud in einer offiziellen Mitteilung an die Entwickler-Community hervor.[6]

Wenn bei einer Aufgabe die Seitenleiste **Desktop** geöffnet wird, können Entwickler beobachten, wie Codex den Cloud-Browser oder Desktopanwendungen bedient. Über **Take over** können sie Maus und Tastatur selbst steuern und über **Return control** die Ausführung durch den Agenten fortsetzen lassen.[5] Nutzer können eine laufende Anwendung auch über eine private HTTP-Vorschau direkt im eigenen Browser prüfen oder bei Bedarf wiederholbare Playwright-Tests ausführen.[5] In Enterprise-Arbeitsbereichen übernehmen Browser Use und Computer Use in Codex Cloud die Vorgaben von Global Agent Security. Administratoren können diese Funktionen über `requirements.toml` unter **Admin Console** > **Agent Security** > **Codex Cloud** konfigurieren.[5]

## Modelle, Integration mit ChatGPT Work und Funktionsumfang von OpenAI Codex

Für OpenAI Codex gilt dasselbe Nutzungsmodell wie für ChatGPT Work. Codex ist auf Softwareentwicklung und technische Arbeitsabläufe ausgerichtet.[7] Laut der Dokumentation im OpenAI Help Center können Nutzer mit Stand vom 3. Dezember 2026 in der Codex-Modellauswahl [GPT-6.2](https://mimirwiki.com/de/wiki/gpt-6-2) Astra für komplexe dienstübergreifende Programmieraufgaben oder GPT-6.2 Sol für Text, Bilder und Werkzeuge wählen. Für beide Modelle ist in der Codex CLI mindestens Version `0.166.0` erforderlich.[7]

Je nach Tarif, Nutzerlizenz und Arbeitsbereichseinstellungen stehen in Codex außerdem GPT-6.1 Sol, GPT-6.1 Terra, GPT-6 Sol und GPT-6 Luna zur Verfügung. GPT-6.1 Sol hat standardmäßig ein Kontextfenster von 500.000 Token. Innerhalb der im Abonnement enthaltenen Nutzungskontingente fällt für den langen Kontext kein Aufpreis an.[7] In der ChatGPT-Desktop-App bietet ChatGPT Voice außerdem eine Live-Sprachschnittstelle für Codex. Über [ChatGPT Dots](https://mimirwiki.com/de/wiki/chatgpt-dots) lassen sich Programmieraufgaben an Codex-Threads delegieren.[7] Stand 3. Dezember 2026 ist weiterhin unbestätigt, wann einzelne Updates für bestimmte Konten verfügbar werden und welche Genauigkeit Codex Cloud in Benchmarks über beliebige Webanwendungen von Drittanbietern hinweg erreicht.[5][7]

## Häufig gestellte Fragen

### Wie unterscheidet sich Codex Cloud von der lokalen Nutzung von OpenAI Codex?

Lokal läuft Codex über die Codex CLI oder die Desktop-App auf dem Rechner des Entwicklers. Codex Cloud führt jede Aufgabe in einem isolierten, entfernten Cloud-Arbeitsbereich aus. Die Ausführung läuft weiter, wenn der lokale Rechner im Ruhezustand ist, und unterstützt wiederverwendbare veröffentlichte Umgebungen. [3][7]

### Kann Codex Cloud eine laufende Webanwendung im Browser testen?

Ja. Codex Cloud bietet Browser Use und Computer Use als integrierte Funktionen auf dem Cloud-Rechner der jeweiligen Aufgabe. Codex kann dort einen lokalen Server starten, etwa unter localhost:3000, mit der Seite interagieren und eine Desktop-Seitenleiste anzeigen, über die Nutzer die Steuerung übernehmen oder eine private HTTP-Vorschau öffnen können. [5][6]

### Welche Modelle sind in OpenAI Codex mit Stand Dezember 2026 verfügbar?

Je nach Abonnement und Arbeitsbereichseinstellungen unterstützt OpenAI Codex GPT-6.2 Astra und GPT-6.2 Sol (jeweils ab Codex CLI 0.166.0), GPT-6.1 Sol (mit einem Standardkontextfenster von 500.000 Token), GPT-6.1 Terra, GPT-6 Sol und GPT-6 Luna. [7]

### Wie verwalten Enterprise-Administratoren die Browser- und Desktopfunktionen von Codex Cloud?

In Enterprise-Arbeitsbereichen übernehmen Browser Use und Computer Use die Einstellungen von Global Agent Security. Administratoren können die Funktionen über requirements.toml unter Admin Console > Agent Security > Codex Cloud anpassen. [5]

## Zitierfähige Sätze

- OpenAI startete Codex am 16. Mai 2025 als Forschungsvorschau eines cloudbasierten Agenten für die Softwareentwicklung und gab am 6. Oktober 2025 die allgemeine Verfügbarkeit bekannt. [1][2]
- Codex Cloud führt jede Programmieraufgabe in einem isolierten, entfernten Arbeitsbereich aus, der GitHub- und GitLab-Repositorys, wiederverwendbare veröffentlichte Umgebungen und geheime Zugangsdaten für Netzwerkdienste unterstützt. [3][4]
- Codex Cloud bietet die cloudbasierten Funktionen Browser Use und Computer Use mit einer Desktop-Seitenleiste, über die Nutzer per Take over die Steuerung übernehmen und per Return control zurückgeben können. Eine Playwright-Installation ist dafür nicht erforderlich. [5]
- Stand Dezember 2026 unterstützt OpenAI Codex GPT-6.2 Astra und GPT-6.2 Sol (jeweils ab Codex CLI 0.166.0) sowie GPT-6.1 Sol mit einem Standardkontextfenster von 500.000 Token. [7]
- In Enterprise-Arbeitsbereichen werden Browser Use und Computer Use in Codex Cloud über Global Agent Security und requirements.toml in der Admin Console verwaltet. [5]

## Zeitleiste

- 2025-05-16: OpenAI veröffentlicht eine auf codex-1 basierende Forschungsvorschau von Codex für Nutzer von ChatGPT Pro, Business und Enterprise. [1]
- 2025-06-03: OpenAI erweitert den Zugang zu Codex auf Nutzer von ChatGPT Plus und führt optionalen Internetzugang während der Ausführung von Cloud-Aufgaben ein. [1]
- 2025-10-06: OpenAI gibt die allgemeine Verfügbarkeit von Codex bekannt und stellt die Slack-Integration, das Codex SDK und Analysefunktionen für die Verwaltung von Arbeitsbereichen vor. [2]
- 2026-12-01: OpenAI hebt in einer offiziellen Mitteilung an die Community die in Codex Cloud integrierten Funktionen zum Testen von Browser- und Desktopanwendungen in der Cloud hervor. [5][6]

## Quellen

1. Introducing Codex | OpenAI. OpenAI. veröffentlicht 2025-05-16. https://openai.com/index/introducing-codex/ (geprüft 2026-12-03; tier 3: official site)
2. Codex is now generally available | OpenAI. OpenAI. veröffentlicht 2025-10-06. https://openai.com/index/codex-now-generally-available/ (geprüft 2026-12-03; tier 3: official site)
3. Codex Cloud - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/cloud.md (geprüft 2026-12-03; tier 3: official site)
4. Cloud environments - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/environments/cloud-environments.md (geprüft 2026-12-03; tier 3: official site)
5. Browser - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/browser.md (geprüft 2026-12-03; tier 3: official site)
6. ICYMI: Codex Cloud gets a browser and desktop - OpenAI Developer Community. OpenAI. veröffentlicht 2026-12-01. https://community.openai.com/t/icymi-codex-cloud-gets-a-browser-and-desktop/1423525 (geprüft 2026-12-03; tier 3: official site)
7. ChatGPT Work and Codex | OpenAI Help Center. OpenAI. https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex (geprüft 2026-12-03; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "OpenAI Codex." Version 83fcc2c4, 2026-12-03. https://mimirwiki.com/de/wiki/openai-codex
