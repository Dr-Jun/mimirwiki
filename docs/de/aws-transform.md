---
title: "AWS Transform"
subtitle: "Agentenbasierter Cloud-Migrations- und kontinuierlicher Software-Modernisierungsdienst von Amazon Web Services"
canonical_url: https://mimirwiki.com/de/wiki/aws-transform
language: de
page_class: entity
revision_sha256: cbefe496a293fb730e29018398e7e8c4326b781ab4f582dc67f2d6e2f15e9a7f
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/aws-transform.md
  txt: https://mimirwiki.com/de/wiki/aws-transform.txt
  json: https://mimirwiki.com/de/wiki/aws-transform.json
  jsonld: https://mimirwiki.com/de/wiki/aws-transform.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-transform
  ko: https://mimirwiki.com/ko/wiki/aws-transform
  ja: https://mimirwiki.com/ja/wiki/aws-transform
  zh: https://mimirwiki.com/zh/wiki/aws-transform
  es: https://mimirwiki.com/es/wiki/aws-transform
  fr: https://mimirwiki.com/fr/wiki/aws-transform
  pt: https://mimirwiki.com/pt/wiki/aws-transform
  ru: https://mimirwiki.com/ru/wiki/aws-transform
  it: https://mimirwiki.com/it/wiki/aws-transform
  hi: https://mimirwiki.com/hi/wiki/aws-transform
  ar: https://mimirwiki.com/ar/wiki/aws-transform
---

# AWS Transform

> AWS Transform ist ein AWS-Dienst für Legacy-Cloud-Migration, Mainframe- und Windows-Modernisierung sowie kontinuierliche Behebung technischer Schulden in GitHub-, GitLab- und Bitbucket-Repositories. Die kontinuierliche Modernisierung erreichte am 3. August 2026 die allgemeine Verfügbarkeit; die re:Invent-Updates vom November 2026 fügten anwendungszentrierte Migration, Verknüpfungen zu AWS-Health-Lebenszyklusereignissen, eine Vorschau eines Mainframe-Build-Agenten und am 30. November 2026 Unterstützung für Amazon EBS Adaptive Volumes (gp3a und io2a) hinzu.

AWS Transform ist ein agentenbasierter Cloud-Migrations- und Software-Modernisierungsdienst von Amazon Web Services (AWS), der Unternehmen dabei unterstützt, Legacy-Workloads aus Rechenzentren zu migrieren, Mainframe- und Windows-Anwendungen zu modernisieren sowie technische Schulden über Code-Repositories hinweg kontinuierlich zu analysieren und zu beheben. Am 15. Juni 2026 stellte AWS eine Vorschau für kontinuierliche Modernisierung in AWS Transform vor, die am 3. August 2026 in den unterstützten AWS-Regionen mit GitHub-, GitLab- und Bitbucket-Repository-Integration allgemein verfügbar wurde. Vor und während der AWS re:Invent im November 2026 erweiterte AWS den Dienst um anwendungszentrierte Migration über den gesamten Lebenszyklus, OAuth-Onboarding und die Integration von AWS-Health-Lebenszyklusereignissen, einen Vorschau-Build-Agenten für Mainframe-Modernisierung mit Unterstützung für Model Context Protocol (MCP)-Coding-Agenten sowie Unterstützung für Amazon EBS Adaptive Volumes bei Migrations-Test- und Cutover-Instanzen.

**Auch bekannt als:** Amazon Web Services Transform, AWS Transform Continuous Modernization

## Wichtige Fakten

- **Anbieter:** Amazon Web Services (AWS) [5]
- **Kontinuierliche Modernisierung:** Vorschau 15. Juni 2026; Allgemeine Verfügbarkeit 3. August 2026 [5]
- **Unterstützte Code-Hosts:** GitHub, GitLab und Bitbucket (mit OAuth-Onboarding) (Stand 2026-12-01) [1]
- **Update vom 29. Nov. 2026:** Build-Agent für Mainframe-Modernisierung (Vorschau, MCP-kompatibel) (Stand 2026-12-01) [2]
- **Update vom 30. Nov. 2026:** Amazon EBS Adaptive Volumes (gp3a, io2a) für Test und Cutover (Stand 2026-12-01) [2]

## Grunddaten

- **Entwickler:** Amazon Web Services (AWS) [5]
- **Dienstkategorie:** Cloud-Migration und kontinuierliche Code-Modernisierung [6]
- **Kern-Workloads:** Rechenzentrumsmigrationen, Mainframe, Windows und Unternehmens-Codebasen [6]
- **Repository-Konnektoren:** GitHub-Organisationen, GitLab-Gruppen, Bitbucket-Arbeitsbereiche [5]
- **Schnittstellen:** Webanwendung, CLI, Kiro Power und MCP-kompatible Coding-Agenten [2]
- **Sicherheitsintegration:** AWS Security Agent und geplante AWS-Health-Lebenszyklusereignisse (PLE) [1]

## Funktionen für kontinuierliche Modernisierung in AWS Transform

**AWS Transform** führte die kontinuierliche Modernisierung am 15. Juni 2026 als Vorschau ein und stellte sie am 3. August 2026 in allen AWS-Regionen allgemein zur Verfügung, in denen AWS Transform unterstützt wird.[5][6] Die Funktion verbindet sich mit GitHub-Organisationen, GitLab-Gruppen und Bitbucket-Arbeitsbereichen, um bedarfsweise oder zeitgesteuerte Analysen über Unternehmens-Repositories hinweg durchzuführen - auf technische Schulden, Sicherheitsprobleme (integriert mit AWS Security Agent), Agenten-Bereitschaft, Modernisierungsbereitschaft sowie benutzerdefinierte Kriterien.[5][6]

Wenn eine Behebung verfügbar ist, führt **AWS Transform** die Analyse und Codeänderungen im AWS-Konto des Kunden aus und erstellt Pull Requests oder Merge Requests mit validierten Aktualisierungen zur menschlichen Überprüfung.[5] Im Vorfeld der AWS re:Invent am 19. November 2026 vereinfachte AWS das Onboarding durch OAuth-Verbindungen und automatische Erstellung von Ausführungsrollen, konsolidierte Behebungen in einem einzigen Pull Request pro Repository, fügte benutzerdefinierte Transformationsdefinitionen (Skills) hinzu und verknüpfte geplante **AWS Health**-Lebenszyklusereignisse (PLE), etwa Hinweise zum Support-Ende von AWS-Lambda-Laufzeiten, direkt mit dem betroffenen Code.[1]

## Anwendungszentrierte Migration und Mainframe-Build-Agent in AWS Transform

Am 19. November 2026 erweiterte AWS **AWS Transform** um anwendungszentrierte Migration über den gesamten Lebenszyklus hinweg. Teams können damit Anwendungsgrenzen und Abhängigkeiten erkennen sowie Geschäftsanwendungen planen, migrieren, validieren und verfolgen, statt einzelne Server isoliert zu verwalten.[4]

Am 29. November 2026 führte **AWS Transform for mainframe** in unterstützten Regionen ohne zusätzliche Kosten eine Vorschau eines Modernisierungs-Build-Agenten ein.[2] Auf Basis genehmigter Anforderungen und einer von Architekten geprüften Architektur automatisiert der Agent die Erstellung einer einzelnen Geschäftsfunktion oder einer vollständig modernisierten Anwendung, legt den generierten Code sowie einen Anforderungsabdeckungsbericht in Amazon S3 ab und lässt sich über die AWS-Transform-Web-App, Kiro, Claude Code, OpenAI Codex, Cursor oder jeden Coding-Agenten mit Unterstützung für das Model Context Protocol (MCP) starten.[2]

## Unterstützung für Amazon EBS Adaptive Volumes in AWS Transform

Laut dem offiziellen Änderungsprotokoll von **AWS Transform** vom 30. November 2026 fügte AWS Transform for migrations Unterstützung für **Amazon EBS Adaptive Volumes** bei Migrations-Test- und Cutover-Instanzen hinzu.[2][3] Teams können die Volume-Typen General Purpose SSD Adaptive (`gp3a`) oder Provisioned IOPS SSD Adaptive (`io2a`) direkt in Startvorlagen auswählen, sodass sich die Abrechnung nach dem tatsächlich genutzten Speicher statt nach der bereitgestellten Kapazität richtet.[2]

Fachberichte von IT Pro zur AWS re:Invent 2026 ordneten die Veröffentlichung in die breitere Initiative von AWS zur Unternehmensmodernisierung während der Konferenz ein.[7]

## Umfang und unbestätigte Details zu AWS Transform

Zeitpläne und technische Details in diesem Artikel zu **AWS Transform** stützen sich auf Ankündigungen im AWS DevOps Blog, Veröffentlichungen in AWS What's New, das Änderungsprotokoll und den Dokumentverlauf des AWS Transform User Guide sowie Berichte von IT Pro mit Stand vom 1. Dezember 2026.[1][2][3][4][5][6][7] Kundenspezifische Migrationsergebnisse, unabhängige Benchmarks zu Kosteneinsparungen und Termine für die allgemeine Verfügbarkeit der Vorschau des Mainframe-Modernisierungs-Build-Agenten bleiben mit Stand vom 1. Dezember 2026 unbestätigt.[2]

## Häufig gestellte Fragen

### Wie viel der Migration und Verwaltung technischer Schulden kann AWS Transform automatisieren?

AWS Transform automatisiert repositoryweite Analysen zu technischen Schulden, Sicherheit und Bereitschaft bedarfsweise oder zeitgesteuert, erstellt validierte Behebungs-Pull-Requests im AWS-Konto des Kunden zur menschlichen Prüfung, bündelt Server in anwendungszentrierte Migrations-Workflows und erstellt in der Vorschau modernisierten Mainframe-Code samt Berichten zur Anforderungsabdeckung. [1][2][4][5]

### Wann erreichte die kontinuierliche Modernisierung in AWS Transform die allgemeine Verfügbarkeit?

AWS kündigte die kontinuierliche Modernisierung am 15. Juni 2026 als Vorschau an und stellte sie am 3. August 2026 in allen AWS-Regionen allgemein zur Verfügung, in denen AWS Transform unterstützt wird. [5][6]

### Was hat AWS Transform am 29. und 30. November 2026 hinzugefügt?

Am 29. November 2026 fügte AWS Transform for mainframe eine Vorschau eines Modernisierungs-Build-Agenten hinzu, der mit der Web-App, Kiro und MCP-kompatiblen Coding-Agenten zusammenarbeitet. Am 30. November 2026 ergänzte AWS Transform for migrations Unterstützung für Amazon EBS Adaptive Volumes (gp3a und io2a) bei Test- und Cutover-Instanzen. [2]

### Welche Quellcode-Plattformen und Entwicklerwerkzeuge sind in AWS Transform integriert?

Die kontinuierliche Modernisierung in AWS Transform verbindet sich über OAuth mit GitHub, GitLab und Bitbucket. Entwickler können zudem über die AWS-Transform-Webanwendung, die CLI, Kiro Power und MCP-kompatible Coding-Agenten arbeiten. [1][2][5]

## Zitierfähige Sätze

- AWS stellte die kontinuierliche Modernisierung in AWS Transform am 15. Juni 2026 als Vorschau vor und machte sie am 3. August 2026 allgemein verfügbar. [5][6]
- Die kontinuierliche Modernisierung von AWS Transform verbindet sich über OAuth mit GitHub, GitLab und Bitbucket und öffnet Pull oder Merge Requests mit validierten Behebungen, die im AWS-Konto des Kunden ausgeführt werden. [1][5]
- Am 19. November 2026 fügte AWS Transform anwendungszentrierte Migration über Erkennung, Planung, Migration, Validierung und Verfolgung hinweg sowie eine Integration geplanter AWS-Health-Lebenszyklusereignisse hinzu. [1][4]
- Am 29. November 2026 startete AWS Transform for mainframe ohne Aufpreis eine Vorschau eines Modernisierungs-Build-Agenten, der Code und einen Abdeckungsbericht nach Amazon S3 ausgibt. [2]
- Der Mainframe-Build-Agent von AWS Transform lässt sich über die AWS-Transform-Web-App, Kiro, Claude Code, OpenAI Codex, Cursor oder jeden MCP-kompatiblen Coding-Agenten aufrufen. [2]
- Am 30. November 2026 fügte AWS Transform for migrations Unterstützung für Amazon EBS Adaptive Volumes (gp3a und io2a) in Startvorlagen für Test- und Cutover-Instanzen hinzu. [2]

## Zeitleiste

- 2026-06-15: AWS kündigt die Vorschau der kontinuierlichen Modernisierung in AWS Transform zur autonomen Erkennung und Behebung technischer Schulden an. [6]
- 2026-08-03: Die kontinuierliche Modernisierung von AWS Transform erreicht die allgemeine Verfügbarkeit in den unterstützten AWS-Regionen. [5]
- 2026-11-19: AWS stellt re:Invent-2026-Updates vor, darunter anwendungszentrierte Migration, Repository-Onboarding per OAuth, benutzerdefinierte Skills und Integration von AWS-Health-Lebenszyklusereignissen. [1][4]
- 2026-11-29: AWS Transform for mainframe startet eine Vorschau eines Modernisierungs-Build-Agenten mit Unterstützung für MCP-kompatible Coding-Agenten. [2]
- 2026-11-30: AWS Transform for migrations ergänzt Unterstützung für Amazon EBS Adaptive Volumes (gp3a und io2a) bei Test- und Cutover-Instanzen. [2]

## Quellen

1. What's new in AWS Transform - continuous modernization for re:Invent 2026. AWS DevOps & Developer Productivity Blog. veröffentlicht 2026-11-19. https://aws.amazon.com/blogs/devops/whats-new-in-aws-transform-continuous-modernization-for-reinvent-2026/ (geprüft 2026-12-01; tier 3: official site)
2. Change log - AWS Transform. AWS Documentation. veröffentlicht 2026-11-30. https://docs.aws.amazon.com/transform/latest/userguide/change-log.html (geprüft 2026-12-01; tier 3: official site)
3. Document history for the AWS Transform User Guide. AWS Documentation. veröffentlicht 2026-11-29. https://docs.aws.amazon.com/transform/latest/userguide/doc-history.html (geprüft 2026-12-01; tier 3: official site)
4. AWS Transform extends application-centric migration across the lifecycle. Amazon Web Services. veröffentlicht 2026-11-19. https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-application-centric-migration/ (geprüft 2026-12-01; tier 3: official site)
5. AWS Transform continuous modernization is now generally available. Amazon Web Services. veröffentlicht 2026-08-03. https://aws.amazon.com/about-aws/whats-new/2026/7/aws-transform-continuous-general-available/ (geprüft 2026-12-01; tier 3: official site)
6. AWS launches a new continuous modernization capability in AWS Transform. Amazon Web Services. veröffentlicht 2026-06-15. https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-continuous-modernization/ (geprüft 2026-12-01; tier 3: official site)
7. AWS has a chance to showcase its maturity at re:Invent 2026. IT Pro. veröffentlicht 2026-11-30. https://www.itpro.com/it-infrastructure/cloud-platforms/aws-has-a-chance-to-showcase-its-maturity-at-re-invent-2026 (geprüft 2026-12-01; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "AWS Transform." Version cbefe496, 2026-12-01. https://mimirwiki.com/de/wiki/aws-transform
