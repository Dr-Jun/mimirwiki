---
title: "Kiro"
subtitle: "Agentenbasierte KI-Softwareentwicklungssuite von Amazon Web Services für IDE, VS Code, CLI, Web, Mobilgeräte und Shared Kiro Crew"
canonical_url: https://mimirwiki.com/de/wiki/kiro
language: de
page_class: entity
revision_sha256: 71fdab4d8da16bebea7fe0601b30efa3fd6a3da03bb02e287812fa1961112acc
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/kiro.md
  txt: https://mimirwiki.com/de/wiki/kiro.txt
  json: https://mimirwiki.com/de/wiki/kiro.json
  jsonld: https://mimirwiki.com/de/wiki/kiro.jsonld
translations:
  en: https://mimirwiki.com/wiki/kiro
  ko: https://mimirwiki.com/ko/wiki/kiro
  ja: https://mimirwiki.com/ja/wiki/kiro
  zh: https://mimirwiki.com/zh/wiki/kiro
  es: https://mimirwiki.com/es/wiki/kiro
  fr: https://mimirwiki.com/fr/wiki/kiro
  pt: https://mimirwiki.com/pt/wiki/kiro
  ru: https://mimirwiki.com/ru/wiki/kiro
  it: https://mimirwiki.com/it/wiki/kiro
  hi: https://mimirwiki.com/hi/wiki/kiro
  ar: https://mimirwiki.com/ar/wiki/kiro
---

# Kiro

> Kiro ist die agentenbasierte KI-Softwareentwicklungssuite von AWS für IDE, VS Code, CLI, Web, Mobilgeräte und Kiro Crew. Am 30. November und 1. Dezember 2026 veröffentlichte AWS Shared Kiro Crew für Team-Arbeitsbereiche mit geteilter Erinnerung und benutzerspezifischer Zuordnung, geräteübergreifender Erinnerungssynchronisierung sowie einer allgemein verfügbaren Unternehmensverwaltung mit Richtlinien in der Kiro Governance Language (KGL) und OpenTelemetry-Metriken.

Kiro ist eine agentenbasierte KI-Softwareentwicklungssuite von Amazon Web Services (AWS), die eine eigenständige Kiro IDE, eine native Visual Studio Code-Erweiterung, eine Befehlszeilenschnittstelle (CLI), Kiro Web, iOS- und Android-Apps sowie einen persistenten Agenten-Arbeitsbereich namens Kiro Crew umfasst. Die Plattform kombiniert spezifikationsgetriebene Entwicklung, Steering-Dateien, Integrationen des Model Context Protocol (MCP), Workflows und geräteübergreifende Erinnerung, damit KI-Agenten Code sitzungsübergreifend planen, implementieren und testen können. Am 30. November und 1. Dezember 2026 stellte AWS während der AWS re:Invent Shared Kiro Crew (Version 0.14.0) für Teamzusammenarbeit, eine kontoweite Erinnerungssynchronisierung über Clients hinweg sowie die allgemeine Verfügbarkeit der Kiro-Unternehmensverwaltung mit Kiro Governance Language (KGL) und OpenTelemetry-Observability vor.

**Auch bekannt als:** AWS Kiro, Kiro IDE, Kiro Crew

## Wichtige Fakten

- **Entwickler:** Amazon Web Services (AWS) [1]
- **Unterstützte Clients:** Kiro IDE, VS Code-Erweiterung, CLI, Web, iOS, Android, Kiro Crew (Stand 2026-12-01) [1]
- **Shared Kiro Crew:** Version 0.14.0 veröffentlicht vom 30. Nov. bis 1. Dez. 2026 mit Crew-API-Schlüssel (Stand 2026-12-01) [2]
- **Unternehmens-Governance:** Allgemein verfügbar am 1. Dez. 2026 mit KGL Policy-as-Code und OpenTelemetry-Metriken (Stand 2026-12-01) [3]
- **VS Code-Erweiterung:** Allgemein verfügbar am 20. Nov. 2026 für macOS, Windows und Linux [6]

## Grunddaten

- **Entwickler:** Amazon Web Services (AWS) [1]
- **Kategorie:** Agentenbasierte KI-Softwareentwicklungsumgebung [1]
- **Kernkomponenten:** Kiro IDE, Kiro for VS Code, Kiro CLI, Kiro Web, Mobil, Kiro Crew [1]
- **Arbeitsbereichsformat:** Gemeinsamer .kiro-Ordner (Spezifikationen, Steering-Dateien, Skills, Hooks, MCP) [6]
- **Richtliniensprache:** Kiro Governance Language (KGL) [3]
- **Observability:** OpenTelemetry-Metriken und Echtzeitereignisse mit VPC-Unterstützung [3]

## Kiro-Produktsuite und VS Code-Erweiterung

**Kiro** ist eine KI-Entwicklungsplattform von Amazon Web Services, die sowohl schnelle interaktive Änderungen (Vibe-Sitzungen) als auch eine strukturierte, spezifikationsgetriebene Entwicklung unterstützt, die Funktionsanfragen in Anforderungen, Entwurfsdokumente und nachverfolgbare Aufgabenlisten übersetzt.[1][6] Im Verlauf des Jahres 2026 erweiterte AWS Kiro um Kiro IDE, Kiro CLI, Kiro Web, Kiro für iOS und Android sowie Kiro Crew, ergänzt durch persistente Kiro-Bots, die eigene Threads, Erinnerungen und Arbeitsbereiche für fortlaufende Aufgaben wie Code-Reviews und Issue-Triage führen.[1]

Am 20. November 2026 stellte AWS **Kiro for VS Code** für macOS, Windows und Linux über den VS Code Marketplace und Open VSX in allen Kiro-Tarifen ohne Änderung der Abrechnung allgemein bereit.[6] Kiro for VS Code liest denselben `.kiro`-Projektordner wie Kiro IDE, sodass Teams Spezifikationen, Steering-Dateien, Skills, Hooks, Powers und MCP-Serverkonfigurationen editorübergreifend teilen können.[6]

## Kiro Crew für Teams und gemeinsame Arbeitsbereiche

Am 30. November und 1. Dezember 2026 führte AWS **Shared Kiro Crew** (Kiro Crew Version 0.14.0) ein und erweiterte Kiro Crew damit von einer persistenten Umgebung für einzelne Entwickler zu einem gemeinsamen Arbeitsbereich für ein gesamtes Engineering-Team.[1][2][5] In einer geteilten Crew teilen Teammitglieder Erinnerungen, Skills, Zeitpläne, Webhooks, verbundene Werkzeuge, Werkzeugberechtigungen und ein Inferenzbudget, während einzelne Entwickler getrennte private Sitzungen für ihre persönliche Arbeit behalten.[2]

Jede geteilte Crew läuft auf vom Kunden gewählter Hardware unter einer eigenen Identität mithilfe eines in der AWS-Konsole erstellten Crew-API-Schlüssels, sodass die Nutzung dem Platz der Crew statt einem einzelnen Benutzer berechnet wird.[5] Jede Aufgabenzuweisung, Korrektur und Genehmigung innerhalb einer geteilten Crew wird der Person zugeordnet, die sie vorgenommen hat, und die AWS-Konsole zeigt den Crew-Status, den letzten Heartbeat sowie die Anzahl der verbundenen Benutzer an.[2][5]

## Kontoweite Kiro-Erinnerungssynchronisierung

Nach der Einführung lokaler Erinnerungen in Kiro IDE und CLI im Oktober 2026 startete AWS am 30. November und 1. Dezember 2026 die kontoweite **Kiro**-Erinnerungssynchronisierung.[4][5] Während Steering-Dateien explizite, von Entwicklern verfasste Regeln speichern, erfasst die Kiro-Erinnerung Konventionen, Repository-Befehle und Korrekturen, die während der Arbeit gelernt wurden.[4][6]

Bei aktivierter Kontosynchronisierung (einschließlich lokaler V3-Sitzungen in CLI 3.8.0 und Kiro IDE) folgen Erinnerungen dem Entwickler über verschiedene Rechner, Kiro Web, Kiro für iOS und Android sowie Kiro Crew hinweg und lassen sich in Kiro Web durchsuchen, filtern, importieren, exportieren oder löschen.[4][5] Für Profile, die über AWS IAM Identity Center oder einen externen Identitätsanbieter verwaltet werden, muss ein Administrator zunächst die Konto-Erinnerungssynchronisierung aktivieren.[5]

## Kiro-Unternehmensverwaltung, KGL und Observability

Am 1. Dezember 2026 brachte AWS die **Kiro-Unternehmensverwaltung** in die allgemeine Verfügbarkeit, die für neue Kiro-Kunden standardmäßig aktiviert ist und bestehenden Kunden über ein Opt-in in der Kiro-Konsole zur Verfügung steht.[3] Die Veröffentlichung konzentriert sich auf drei Governance-Bereiche: granulare Kontrollen über Profile, Gruppen und Benutzer hinweg; Policy-as-Code über die **Kiro Governance Language (KGL)** und APIs; sowie nahezu Echtzeit-Transparenz durch **OpenTelemetry**-Metriken und Echtzeitereignisse mit VPC-Unterstützung.[3]

Administratoren können spezifische KI-Modelle, freigegebene MCP-Registries und -Werkzeuge, Websuche und -abruf, Shell-Befehle, Dateilese- und -schreibzugriffe, die Verteilung von Steering-Dateien, Subagenten, Erinnerungen, Cloud-Sitzungen, Sandbox-Regeln, die Erstellung von API-Schlüsseln, die Anmeldung per Gerätecode, Prompt-Protokollierung und Kostenkontrollen zulassen, verweigern oder eine Entwicklerbestätigung verlangen.[3]

## Umfang von Kiro und unbestätigte Angaben

Funktionen, Versionsnummern und Veröffentlichungsdaten in diesem **Kiro**-Artikel stammen aus dem AWS News Blog sowie offiziellen Kiro-Blogbeiträgen und Changelogs, die am 1. Dezember 2026 überprüft wurden.[1][2][3][4][5][6] Tatsächliche Einführungsraten in Unternehmen, unabhängige Produktivitäts-Benchmarks und gestaffelte Enterprise-Platzpreise für Shared Kiro Crew sind zum Stand 1. Dezember 2026 weiterhin unbestätigt.[2][5]

## Häufig gestellte Fragen

### Wie verwaltet Shared Kiro Crew Teamwissen, Berechtigungen und Nutzung?

In Shared Kiro Crew teilen Teammitglieder Erinnerungen, Skills, Zeitpläne, Webhooks, verbundene Werkzeuge und ein Inferenzbudget in einem einzigen Arbeitsbereich, während persönliche Agentensitzungen getrennt bleiben. Jede Crew verbindet sich mit einem eigenen Crew-API-Schlüssel und eigener Platzabrechnung in der AWS-Konsole, und jede Anfrage, Korrektur und Genehmigung wird dem jeweiligen Teammitglied zugeordnet protokolliert. [2][5]

### Wie setzt die Kiro-Unternehmensverwaltung organisatorische Richtlinien durch?

Mit der seit dem 1. Dezember 2026 allgemein verfügbaren Kiro-Unternehmensverwaltung können Administratoren Organisations-, Gruppen- und Benutzerrichtlinien über Kiro Governance Language (KGL) und APIs definieren. Richtlinien können Modelle, MCP-Server, Shell-Befehle, Dateizugriffe, Erinnerungen und Kostenkontrollen zulassen, verweigern oder eine Bestätigung anfordern, kombiniert mit OpenTelemetry-Metriken und Echtzeitereignissen. [3]

### Worin besteht der Unterschied zwischen Kiro Steering-Dateien und der Kiro-Erinnerung?

Steering-Dateien speichern explizite Regeln, die von Entwicklern verfasst und gepflegt werden, während die Erinnerung automatisch Präferenzen, Repository-Befehle und Korrekturen erfasst, die während der Sitzungen entdeckt werden. Seit dem 30. November und 1. Dezember 2026 lassen sich Erinnerungen zwischen Kiro IDE, CLI, Web, mobilen Apps und Kiro Crew synchronisieren. [4][5]

### Können Teams Kiro IDE und Visual Studio Code im selben Projekt gemeinsam verwenden?

Ja. Kiro for VS Code (seit dem 20. November 2026 für macOS, Windows und Linux allgemein verfügbar) liest denselben .kiro-Ordner wie Kiro IDE, sodass Spezifikationen, Steering-Dateien, Skills, Hooks, Powers und MCP-Serverkonfigurationen ohne Änderungen bidirektional funktionieren. [6]

## Zitierfähige Sätze

- AWS hat Kiro for VS Code am 20. November 2026 für macOS, Windows und Linux allgemein verfügbar gemacht und teilt dabei denselben .kiro-Projektordner wie Kiro IDE. [6]
- Shared Kiro Crew (Version 0.14.0) ermöglicht es einem Engineering-Team, einen gemeinsamen persistenten Agenten-Arbeitsbereich, Erinnerungen, Skills, verbundene Werkzeuge und ein Inferenzbudget zu nutzen und jede Aktion ihrem Urheber zuzuordnen. [2][5]
- Eine Shared Kiro Crew verbindet sich über einen in der AWS-Konsole konfigurierten Crew-API-Schlüssel und verfügt über einen eigenen abgerechneten Platz unabhängig von einzelnen Entwicklerplätzen. [5]
- Die kontoweite Kiro-Erinnerungssynchronisierung verbindet Kiro IDE, Kiro CLI (3.8.0), Kiro Web, Kiro für iOS und Android sowie Kiro Crew und erfordert bei IAM Identity Center oder externen Identitätsanbietern ein Opt-in durch den Administrator. [4][5]
- Die Kiro-Unternehmensverwaltung erreichte am 1. Dezember 2026 die allgemeine Verfügbarkeit mit Kiro Governance Language (KGL) Policy-as-Code, granularen Profil-/Gruppen-/Benutzerkontrollen und OpenTelemetry-Observability. [3]
- Die Kiro-Unternehmensverwaltung ist zum Stand 1. Dezember 2026 für neue Kiro-Kunden standardmäßig aktiviert und für bestehende Kunden als Konsolen-Opt-in verfügbar. [3]

## Zeitleiste

- 2026-10-01: AWS führt lokale Erinnerungsfunktionen in Kiro IDE und Kiro CLI ein. [4]
- 2026-11-20: AWS bringt Kiro for VS Code für macOS, Windows und Linux über den VS Code Marketplace und Open VSX in die allgemeine Verfügbarkeit. [6]
- 2026-11-30: Auf der AWS re:Invent stellt AWS Shared Kiro Crew (0.14.0), die Erinnerungssynchronisierung für Kiro CLI 3.8.0 sowie die Erinnerungsverwaltung in Kiro Web vor. [1][5]
- 2026-12-01: Kiro veröffentlicht detaillierte Ankündigungen zu Shared Kiro Crew, geräteübergreifender Erinnerungssynchronisierung und der allgemein verfügbaren Kiro-Unternehmensverwaltung mit KGL und OpenTelemetry. [2][3][4]

## Quellen

1. AWS builds new paths from idea to app for developers. AWS News Blog. veröffentlicht 2026-11-30. https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/ (geprüft 2026-12-01; tier 3: official site)
2. Shared Kiro Crew: one AI agent workspace for your whole team. Kiro (AWS). veröffentlicht 2026-12-01. https://kiro.dev/blog/crew-for-teams/ (geprüft 2026-12-01; tier 3: official site)
3. Kiro enterprise management offers policy-as-code governance and OpenTelemetry observability. Kiro (AWS). veröffentlicht 2026-12-01. https://kiro.dev/blog/enterprise-management/ (geprüft 2026-12-01; tier 3: official site)
4. Your memories now carry across Kiro and into Kiro Crew. Kiro (AWS). veröffentlicht 2026-12-01. https://kiro.dev/blog/memory/ (geprüft 2026-12-01; tier 3: official site)
5. Changelog - Kiro. Kiro (AWS). veröffentlicht 2026-11-30. https://kiro.dev/changelog/ (geprüft 2026-12-01; tier 3: official site)
6. Introducing Kiro for VS Code. Kiro (AWS). veröffentlicht 2026-11-20. https://kiro.dev/blog/kiro-for-vs-code/ (geprüft 2026-12-01; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Kiro." Version 71fdab4d, 2026-12-01. https://mimirwiki.com/de/wiki/kiro
