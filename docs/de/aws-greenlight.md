---
title: "AWS Greenlight"
subtitle: "AWS-Dienst für automatisiertes Schließen, der Geschäftsregeln in verifizierte externe Richtlinien für KI-Agenten umwandelt"
canonical_url: https://mimirwiki.com/de/wiki/aws-greenlight
language: de
page_class: entity
revision_sha256: d98b1e4d63f3361b45732fbcd0fcaf19235c14f289bc0f4087c20b98d2c6a88c
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/aws-greenlight.md
  txt: https://mimirwiki.com/de/wiki/aws-greenlight.txt
  json: https://mimirwiki.com/de/wiki/aws-greenlight.json
  jsonld: https://mimirwiki.com/de/wiki/aws-greenlight.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-greenlight
  ko: https://mimirwiki.com/ko/wiki/aws-greenlight
  ja: https://mimirwiki.com/ja/wiki/aws-greenlight
  zh: https://mimirwiki.com/zh/wiki/aws-greenlight
  es: https://mimirwiki.com/es/wiki/aws-greenlight
  fr: https://mimirwiki.com/fr/wiki/aws-greenlight
  pt: https://mimirwiki.com/pt/wiki/aws-greenlight
  ru: https://mimirwiki.com/ru/wiki/aws-greenlight
  it: https://mimirwiki.com/it/wiki/aws-greenlight
  hi: https://mimirwiki.com/hi/wiki/aws-greenlight
  ar: https://mimirwiki.com/ar/wiki/aws-greenlight
---

# AWS Greenlight

> AWS Greenlight wurde am 1. Dezember 2026 auf der AWS re:Invent als Vorschauversion angekündigt. Der Dienst übersetzt natürlichsprachliche oder dokumentierte Verfahren in formale Logik und nutzt seinen Dogwood-Analyzer, um jede mögliche Abfolge von Agenten-Tool-Aufrufen in einer Sitzung zu prüfen, bevor Richtlinien aktiviert werden. Anders als Unit-Tests, die nur geschriebene Beispiele prüfen, meldet Greenlight, ob eine Regel Verified, Not verified (mit Gegenbeispiel-Trace) oder Inconclusive ist, und kann frühere Aufrufprotokolle erneut abspielen, um die Auswirkungen vorab anzuzeigen. Zeitplan für die allgemeine Verfügbarkeit und der Umfang nach der Vorschau sind noch nicht angekündigt.

AWS Greenlight (offiziell dokumentiert als AWS Greenlight for Agents) ist ein Dienst für automatisiertes Schließen von Amazon Web Services (AWS), der dokumentierte Geschäftsregeln in externe Richtlinien umwandelt, die festlegen, welche Tool-Aufrufe ein KI-Agent ausführen darf.

**Auch bekannt als:** AWS Greenlight for Agents

## Wichtige Fakten

- **Anbieter:** Amazon Web Services (AWS) [1]
- **Vorschau-Veröffentlichung:** 1. Dezember 2026 (AWS re:Invent) [1]
- **Kerntechnologie:** Automatisiertes Schließen / formale Logik (Dogwood-Analyzer) [5]
- **Prüfergebnisse:** Verified, Not verified (mit Trace) oder Inconclusive [5]
- **Status (Stand 2026-12-02):** Vorschauversion gemäß den AWS-Servicebedingungen (Stand 2026-12-02) [5]

## Grunddaten

- **Dienstname:** AWS Greenlight (AWS Greenlight for Agents) [5]
- **Anbieter:** Amazon Web Services (AWS) [1]
- **Ankündigungsdatum:** 1. Dezember 2026 [1]
- **Freigabestadium:** Vorschau (Änderungen vorbehalten) [5]
- **Verifizierungs-Engine:** Dogwood-Analyzer (Solver für formale Logik) [6]
- **Durchsetzungsschicht:** Externe deterministische Tool-Aufruf-Richtlinien [3]
- **Verwandte AWS-Technologie:** Gleiche Klasse für automatisiertes Schließen wie IAM Access Analyzer [5]
- **Frühes Partnerinteresse:** Accenture, Datadog, Delta, PwC, Salesforce, ServiceNow [3]

## Überblick über AWS Greenlight und Vorschau vom Dezember 2026

AWS Greenlight (AWS Greenlight for Agents) wurde am 1. Dezember 2026 von Amazon Web Services während der AWS re:Invent als Vorschauversion angekündigt.[1][2][3] AWS positioniert den Dienst als externe deterministische Kontrollschicht für autonome KI-Agenten und wendet dabei formale Techniken des automatisierten Schließens an, die AWS seit einem Jahrzehnt in Systemen wie IAM Access Analyzer einsetzt.[3][5]

In der Ankündigung nannte Amazon Accenture, Datadog, Delta Air Lines, PwC, Salesforce und ServiceNow als Unternehmen, die AWS Greenlight prüfen, um geschäftliche Grenzen für autonome Agenten durchzusetzen, ohne eigene Spezialisten für formale Methoden zu benötigen.[3]

## Wie AWS Greenlight Regeln umwandelt und Agentenrichtlinien verifiziert

Organisationen übergeben dokumentierte Abläufe oder natürlichsprachliche Geschäftsregeln an AWS Greenlight, das diese in durchsetzbare Richtlinien übersetzt, die steuern, welche Tool-Aufrufe ein KI-Agent vornehmen darf.[5] Vor der Aktivierung wandelt Greenlight diese Richtlinien in formale Logik um und lässt einen Solver über jede mögliche Abfolge von Tool-Aufrufen innerhalb einer Sitzung laufen, um zu prüfen, ob ein Pfad gegen die beabsichtigte Regel verstößt.[5]

Im Erstattungsbeispiel von AWS gilt: Wenn eine Unternehmensrichtlinie für jede Rückerstattung über 500,00 US-Dollar eine Genehmigung durch eine Führungskraft verlangt, erzeugt Greenlight eine Richtlinie, die höhere Rückerstattungen ablehnt, bis der Genehmigungs-Tool-Aufruf erfolgt ist. Zudem spielt der Dienst frühere Aufrufverläufe erneut ab, um zu zeigen, welche historischen Aufrufe blockiert worden wären, und verifiziert, dass keine Aufrufsequenz in einer Sitzung die Genehmigung umgehen kann.[5]

## Ergebnisse des Dogwood-Analyzers von AWS Greenlight und dokumentierte Einschränkungen

Laut dem Benutzerhandbuch zu AWS Greenlight werden Richtlinienprüfungen vom Dogwood-Analyzer anhand des Richtliniensatzes, des erzeugten Tool-Schemas und von Annahmen darüber durchgeführt, wie die Plattform Aufrufe protokolliert.[6] Jede Prüfung liefert neben ihren Annahmen einen eindeutigen Status: Verified, Verified assuming (wenn das Rückgabeverhalten eines Tools nicht direkt eingesehen werden kann), Verified not replayed, Holds only for these spellings (für exakte Zeichenketten- oder Musterregeln), Not verified (mit Rückgabe eines Gegenbeispiel-Aufruf-Traces) oder Inconclusive.[5][6]

AWS dokumentiert gesonderte Einschränkungen für Richtlinienanalyse, Berechtigungsprüfung und Netzwerkprüfung und weist darauf hin, dass Regeln für exakte Zeichenketten nicht automatisch alternative Schreibweisen desselben Werts abdecken und Greenlight die interne Logik im Rückgabewert eines externen Tool-Aufrufs nicht einsehen kann.[6]

## Vorschaustatus von AWS Greenlight und unbestätigte Punkte

AWS Greenlight for Agents wird als Vorschauversion gemäß den AWS-Servicebedingungen bereitgestellt und kann sich weiterhin ändern.[5]

Mit Stand vom 2. Dezember 2026 hat AWS weder ein Datum für die allgemeine Verfügbarkeit (GA), noch Preise oder erweiterte Plattformabdeckung nach der Vorschau noch unabhängig gemessene Compliance-Ergebnisse im Produktivbetrieb bei einführenden Unternehmen bekannt gegeben.[1][5][7]

## Häufig gestellte Fragen

### Wie setzt AWS Greenlight natürlichsprachliche Geschäftsregeln bei KI-Agenten durch?

AWS Greenlight wandelt dokumentierte oder natürlichsprachliche Geschäftsregeln in formale Richtlinien zur Steuerung von Agenten-Tool-Aufrufen um, spielt frühere Aufrufprotokolle zur Auswirkungsvorschau erneut ab und prüft vor der Durchsetzung per Verifikation mit formaler Logik jede mögliche Aufrufsequenz. [5]

### Was ist der Dogwood-Analyzer in AWS Greenlight?

Der Dogwood-Analyzer ist die Engine für automatisiertes Schließen von AWS Greenlight. Sie liest Richtliniensatz, Tool-Schemas und Annahmen zur Plattformprotokollierung ein und liefert Status wie Verified, Not verified (mit Gegenbeispiel-Trace) oder Inconclusive. [5][6]

### Welche Einschränkungen dokumentiert AWS für AWS Greenlight?

AWS weist darauf hin, dass Greenlight nicht einsehen kann, was ein externer Tool-Aufruf intern tatsächlich zurückgibt, dass Richtlinien für exakte Zeichenketten oder Muster nur für diese konkreten Schreibweisen gelten und dass Vorschaufunktionen Änderungen unterliegen. [5][6]

### Ist AWS Greenlight allgemein verfügbar?

Nein. Mit Stand vom 2. Dezember 2026 befindet sich AWS Greenlight for Agents als Vorschauversion gemäß den AWS-Servicebedingungen in der Preview, und ein Termin für die allgemeine Verfügbarkeit wurde nicht bekannt gegeben. [1][5]

## Zitierfähige Sätze

- AWS hat AWS Greenlight for Agents am 1. Dezember 2026 während der AWS re:Invent als Vorschauversion angekündigt. [1][2][3]
- AWS Greenlight wandelt Geschäftsregeln in externe Richtlinien zur Steuerung von Tool-Aufrufen von KI-Agenten um und verifiziert sie mittels automatisiertem Schließen auf Basis formaler Logik. [3][5]
- AWS Greenlight nutzt den Dogwood-Analyzer, um Status wie Verified, Not verified mit Gegenbeispiel-Trace oder Inconclusive zusammen mit expliziten Annahmen auszugeben. [5][6]
- AWS Greenlight kann frühere Aufrufprotokolle vor Aktivierung einer Richtlinie erneut abspielen, um anzuzeigen, welche historischen Aktionen blockiert worden wären. [5]
- Amazon nannte Accenture, Datadog, Delta Air Lines, PwC, Salesforce und ServiceNow unter den Unternehmen, die AWS Greenlight evaluieren. [3]

## Zeitleiste

- 2026-12-01: AWS kündigt auf der AWS re:Invent die Vorschauversion von AWS Greenlight for Agents an und veröffentlicht Benutzerdokumentation sowie Einschränkungen. [1][2][3][5]

## Quellen

1. AWS Greenlight Preview Announcement. Amazon Web Services. veröffentlicht 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/ (geprüft 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. veröffentlicht 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (geprüft 2026-12-02; tier 3: official site)
3. AWS Greenlight lets organizations trust AI agents with their most complex work. Amazon (About Amazon). veröffentlicht 2026-12-01. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents (geprüft 2026-12-02; tier 3: official site)
4. AWS Greenlight Product Page. Amazon Web Services. https://aws.amazon.com/greenlight/ (geprüft 2026-12-02; tier 3: official site)
5. What is AWS Greenlight for Agents? - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html (geprüft 2026-12-02; tier 3: official site)
6. Limitations of AWS Greenlight for Agents - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html (geprüft 2026-12-02; tier 3: official site)
7. AWS Greenlight FAQs. Amazon Web Services. https://aws.amazon.com/greenlight/faqs/ (geprüft 2026-12-02; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "AWS Greenlight." Version d98b1e4d, 2026-12-02. https://mimirwiki.com/de/wiki/aws-greenlight
