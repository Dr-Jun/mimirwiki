---
title: "Claude Ship"
subtitle: "Suite von Anthropic-Agenten zur Prüfung, Korrektur und Freigabe von GitHub-Pull-Requests"
canonical_url: https://mimirwiki.com/de/wiki/claude-ship
language: de
page_class: entity
revision_sha256: dfe92f9a618ed2492106643c817d70a7341571cbb5846ddcc3a861c52cc6114c
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/claude-ship.md
  txt: https://mimirwiki.com/de/wiki/claude-ship.txt
  json: https://mimirwiki.com/de/wiki/claude-ship.json
  jsonld: https://mimirwiki.com/de/wiki/claude-ship.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-ship
  ko: https://mimirwiki.com/ko/wiki/claude-ship
  ja: https://mimirwiki.com/ja/wiki/claude-ship
  zh: https://mimirwiki.com/zh/wiki/claude-ship
  es: https://mimirwiki.com/es/wiki/claude-ship
  fr: https://mimirwiki.com/fr/wiki/claude-ship
  pt: https://mimirwiki.com/pt/wiki/claude-ship
  ru: https://mimirwiki.com/ru/wiki/claude-ship
  it: https://mimirwiki.com/it/wiki/claude-ship
  hi: https://mimirwiki.com/hi/wiki/claude-ship
  ar: https://mimirwiki.com/ar/wiki/claude-ship
---

# Claude Ship

> Claude Ship ist Anthropics Suite aus drei GitHub-Pull-Request-Agenten für die Pläne Claude Team und Enterprise: Code Review (allgemein verfügbar), PR Steward (öffentliche Beta) und Claude Approvals (öffentliche Beta). Angekündigt am 2026-11-23, automatisiert sie die Befunde von Code Reviews, Korrektur-Commits und richtlinienbasierte Freigabeprüfungen. Die Durchsetzung von Merges bleibt bei den Repository-Einstellungen und den GitHub-Regeln.

Claude Ship ist eine von Anthropic entwickelte Gruppe von KI-Agenten, die GitHub-Pull-Requests prüfen, Korrekturen dazu hochladen und Richtlinien für Freigaben auswerten. Claude Ship wurde am 2026-11-23 angekündigt und umfasst drei Agenten: Code Review (seit dem 2026-10-15 allgemein verfügbar), PR Steward (öffentliche Beta) und Claude Approvals (öffentliche Beta). Claude Ship ist für die Pläne Claude Team und Enterprise verfügbar und arbeitet mit den Repository-Einstellungen sowie den Branch-Schutzregeln bzw. Rulesets von GitHub zusammen.

**Auch bekannt als:** Claude-Ship-Agenten, /ship

## Wichtige Fakten

- **Entwickler:** Anthropic [1]
- **Ankündigungsdatum:** 2026-11-23 [1]
- **Komponentenstatus:** Code Review: allgemein verfügbar; PR Steward und Claude Approvals: öffentliche Beta (Stand 2026-11-24) [1]
- **Berechtigte Pläne:** Claude-Team- und Enterprise-Pläne auf GitHub (Stand 2026-11-24) [4]

## Grunddaten

- **Entwickler:** Anthropic [1]
- **Angekündigt:** 2026-11-23 [1]
- **Komponenten:** Code Review, PR Steward, Claude Approvals [4]
- **Status von Code Review:** Allgemein verfügbar (seit 2026-10-15; Forschungsvorschau seit 2026-03-09) (Stand 2026-11-24) [3]
- **Status von PR Steward:** Öffentliche Beta (Stand 2026-11-24) [5]
- **Status von Claude Approvals:** Öffentliche Beta (Stand 2026-11-24) [6]
- **Plattform:** GitHub (github.com; GitHub Enterprise Server für Code Review und PR Steward unterstützt) (Stand 2026-11-24) [5]
- **Pläne:** Claude Team und Enterprise (Stand 2026-11-24) [4]
- **Abrechnungsmodell:** Nutzungsabrechnung nach Tokens; Claude Approvals hat keine Grundgebühr, aber Richtlinien-Klassifikatoren und ausgelöste Code Reviews werden nach Tokens abgerechnet (Stand 2026-11-24) [1]
- **CLI-Einstiegspunkt:** Befehl /ship in Claude Code [4]

## Überblick über Claude Ship und Versionsgeschichte

Claude Ship ist eine Reihe von Agenten von [Anthropic](https://mimirwiki.com/de/wiki/anthropic), die GitHub-Pull-Requests durch Prüfung, Korrekturen und richtlinienbasierte Freigabeprüfungen führen sollen.[1][4] Anthropic kündigte Claude Ship am 2026-11-23 an. Dabei wurde das bestehende Produkt Code Review mit zwei neuen Agenten in öffentlicher Beta kombiniert: PR Steward und Claude Approvals.[1] Die unabhängigen Technologiemedien TechCrunch und The Verge berichteten am selben Tag über die Einführung.[11][12]

Code Review ist älter als die breitere Einführung von Claude Ship: Anthropic stellte Code Review am 2026-03-09 als Forschungsvorschau für Team- und Enterprise-Organisationen vor und kündigte die allgemeine Verfügbarkeit am 2026-10-15 an.[2][3] Stand 2026-11-24 ist Code Review allgemein verfügbar, während PR Steward und Claude Approvals weiterhin in öffentlicher Beta sind. Ein Termin für die allgemeine Verfügbarkeit wurde für beide nicht angekündigt.[1][5][6] Entwickler können `/ship` außerdem in Claude Code für einzelne Pull Requests aufrufen, um Änderungen zu pushen, einen Pull Request zu öffnen, ein Review auszuführen sowie auf Feedback und fehlgeschlagene Checks zu reagieren.[1][4]

## Claude-Ship-Agenten und Pull-Request-Workflow

Claude Ship verteilt die Bearbeitung von Pull Requests auf drei Agenten, die auf konfigurierten Repositories automatisch laufen können.[1][4]

- **Code Review** prüft einen Pull Request im Kontext der umgebenden Codebasis durch mehrere parallel arbeitende Agenten, verifiziert Befunde, um falsch positive Ergebnisse auszufiltern, sortiert Probleme nach Schweregrad und veröffentlicht einen Übersichtskommentar sowie Inline-Kommentare in den betroffenen Zeilen.[2][4] Administratoren können pro Repository die Prüfstufen `Quick`, `Standard` (Standard) oder `Deep` wählen.[3] Anthropic erklärte bei der allgemeinen Verfügbarkeit, dass die meisten Reviews in 6 bis 10 Minuten abgeschlossen waren, verglichen mit etwa 20 Minuten während der Forschungsvorschau.[2][3] Im Claude-Code-Team berichtete Anthropic, dass sich die zusammengeführten Pull Requests von Juni bis September 2026 mehr als verdoppelten, während der Anteil zurückgesetzter Pull Requests um mehr als 40 % sank.[1]
- **PR Steward** überwacht offene Pull Requests in einer Cloud-Sitzung und pusht Commits, um fehlschlagende CI-Checks für geänderten Code, Merge-Konflikte, Review-Feedback von Personen oder Review-Tools wie Code Review sowie den Check von Claude Approvals zu beheben.[1][5] Nach jedem Push veröffentlicht PR Steward einen Kommentar, der beschreibt, was geändert wurde und wie sich das rückgängig machen lässt.[1] Entwickler können PR Steward steuern, indem sie `@claude` mit Anweisungen kommentieren. Sie können ihn stoppen, indem sie `@claude stop` kommentieren oder das Label `claude-pr-steward-watching` entfernen.[1][5] Standardmäßig überspringt PR Steward Draft-Pull-Requests, Pull Requests aus Forks, von Bots geöffnete Pull Requests sowie Autoren ohne Schreibzugriff.[5] In der Produktdokumentation heißt es, PR Steward sei so konzipiert, dass er Pull Requests weder genehmigt noch zusammenführt.[4][5]
- **Claude Approvals** wertet Pull Requests anhand einer Richtliniendatei aus, die im Repository unter `.claude/approvals.yml` liegt, und fügt einen Status-Check `Claude Approvals` hinzu, der angibt, wer noch genehmigen muss.[6] Richtlinienregeln können Dateipfadmuster, erforderliche menschliche Genehmigungsplätze und die Festlegung enthalten, ob Claude nur kommentiert oder eine genehmigende Review abgeben darf. Außerdem können Bedingungen auf Basis von Fakten des Pull Requests oder natürlichsprachlicher Klassifikatoren formuliert werden.[1][6] Bedingungen können keine CI-Ergebnisse auslesen. CI-Checks müssen daher in GitHub als separate erforderliche Checks bestehen bleiben.[6] Anthropic empfiehlt, Richtlinien im Modus `observe` zu starten. In diesem Modus meldet der Check, was die Richtlinie entscheiden würde, ohne Merges zu blockieren.[1][6]

## Claude Ship und die Merge-Kontrollen von GitHub

Claude Ship stützt sich auf die Repository-Einstellungen und die Governance-Funktionen von GitHub, um festzulegen, was tatsächlich zusammengeführt werden kann.[4] Anthropic weist in seiner Dokumentation darauf hin, dass Claude Ship KI einsetzt und Fehler, Sicherheitslücken oder andere Probleme übersehen kann. Organisationen wird deshalb empfohlen, Branch-Schutzregeln zu verwenden, um vor dem Merge die gewünschten Genehmigungen zu verlangen.[4]

Bei Claude Approvals blockiert der Check einen Merge nur dann, wenn er in GitHub als erforderlicher Check konfiguriert ist, und im Modus observe normalerweise nicht.[4][6] Die Dokumentation warnt außerdem, dass ein Pull Request ohne Review durch eine weitere Person zusammengeführt werden kann, wenn der Check nicht erforderlich ist, wenn eine Regel dem Autor erlaubt, den einzigen Platz zu besetzen (`seats: 1`) oder `seats: 0` setzt, wenn GitHub die genehmigende Review von Claude auf eine einzige erforderliche Genehmigung anrechnet oder wenn eine Regel Claude genehmigen lässt, ohne dass Code Review vorher bestanden werden muss.[6] Zudem beendet das Hinzufügen einer Richtliniendatei `.claude/approvals.yml` automatische Code Reviews für abgedeckte Dateien, sofern eine Regel nicht ausdrücklich `claude/code_review` auflistet.[6]

Auf Seiten von GitHub erfolgt die Durchsetzung von Merges über Plattformfunktionen wie Merge-Queues für Pull Requests (allgemein verfügbar seit 2023-07-12), Regeln für erforderliche Reviewer in Repository-Rulesets (allgemein verfügbar seit 2026-02-17, mit Unterstützung für Team-Genehmigungen und `!`-Muster zur Negation von Pfaden) sowie die automatische Migration von klassischen Branch-Schutzregeln zu Repository-Rulesets (veröffentlicht am 2026-08-11).[8][9][10]

## Verfügbarkeit, Einrichtung und Abrechnung von Claude Ship

Claude Ship ist seit dem 2026-11-24 für GitHub-Repositories in den Plänen Claude Team und Enterprise verfügbar.[1][4] Ein Owner in der Claude-Organisation aktiviert Code Review und PR Steward unter Organization settings > Claude Ship auf claude.ai, verbindet ein GitHub-Konto und verknüpft die Claude GitHub App, die von einem GitHub-Organisations-Owner installiert wurde. Die Reviews laufen auf der Infrastruktur von Anthropic, ohne dass Workflow-Dateien zu den Repositories hinzugefügt werden.[5][7] Claude Approvals wird aktiv, sobald die Voraussetzungen erfüllt sind und eine Person mit Merge-Berechtigung `.claude/approvals.yml` auf den Standard-Branch hinzufügt. Ein Owner der Claude-Organisation kann Approvals jedoch organisationsweit deaktivieren.[1][6]

| Agent | Status (Stand 2026-11-24) | GitHub-Umgebung | Compliance-Ausnahmen |
| --- | --- | --- | --- |
| Code Review | Allgemein verfügbar | github.com und GitHub Enterprise Server | Zero Data Retention, HIPAA-Konfiguration, CMEK |
| PR Steward | Öffentliche Beta | github.com und GitHub Enterprise Server (Port 443) | Zero Data Retention, HIPAA-Konfiguration, CMEK |
| Claude Approvals | Öffentliche Beta | github.com (einschließlich GitHub Enterprise Cloud) | Zero Data Retention, HIPAA-Konfiguration, CMEK; kann nicht mit FERPA oder Access Transparency starten |

Die Nutzung von Code Review und PR Steward wird nach Tokens abgerechnet. Administratoren können monatliche Ausgabenlimits festlegen.[1][5] Claude Approvals hat keine Grundgebühr, doch fallen Tokenkosten für Klassifikator-Auswertungen und für durch eine Richtlinie ausgelöste Code Reviews an, auch im Modus observe.[1][6] Das lokale Ausführen von `/ship` in Claude Code zählt als reguläre Claude-Code-Nutzung.[1] Bei der Ankündigung am 2026-11-23 erklärte Anthropic, dass berechtigte Claude-Enterprise-Organisationen bis zum 2027-01-15 mindestens 10.000 US-Dollar an Claude-Ship-Guthaben beanspruchen können. Das Guthaben ist 30 Tage nach der Einlösung gültig.[1]

## Häufig gestellte Fragen

### Welche drei Agenten gehören zu Claude Ship?

Claude Ship besteht aus Code Review (allgemein verfügbar), PR Steward (öffentliche Beta) und Claude Approvals (öffentliche Beta). Code Review veröffentlicht nach Schweregrad sortierte Befunde, PR Steward pusht Korrektur-Commits für fehlschlagende Checks, Konflikte und Review-Kommentare, und Claude Approvals wertet Pull Requests anhand einer Richtliniendatei im Repository aus. [1][4]

### Kann PR Steward einen GitHub-Pull-Request genehmigen oder zusammenführen?

Nein. Laut Dokumentation von Anthropic ist PR Steward so konzipiert, dass er Pull Requests weder genehmigt noch zusammenführt. Teams müssen sich für die Durchsetzung erforderlicher Genehmigungen vor dem Merge auf die Branch-Schutzregeln oder Rulesets von GitHub verlassen. [4][5]

### Wie funktioniert der Modus observe bei Claude Approvals?

Im Modus observe läuft der Check Claude Approvals auf Pull Requests und zeigt an, was die Richtlinie in `.claude/approvals.yml` entscheiden würde, ohne eine Merge-Sperre durchzusetzen. Die Tokenabrechnung gilt im Modus observe dennoch für Klassifikator-Läufe und durch die Richtlinie ausgelöste Code Reviews. [1][6]

### Welche Organisationen können Claude Ship nicht nutzen?

Stand 2026-11-24 ist Claude Ship nicht für Organisationen verfügbar, bei denen Zero Data Retention aktiviert ist, die HIPAA-Konfiguration angewendet wird oder vom Kunden verwaltete Verschlüsselungsschlüssel (CMEK) eingesetzt werden. Zudem kann Claude Approvals in Organisationen mit FERPA- oder Access-Transparency-Einstellungen nicht starten. [1][6]

## Zitierfähige Sätze

- Anthropic kündigte Claude Ship am 2026-11-23 für die Pläne Claude Team und Enterprise auf GitHub an. [1]
- Code Review startete am 2026-03-09 als Forschungsvorschau und erreichte am 2026-10-15 die allgemeine Verfügbarkeit. [2][3]
- Stand 2026-11-24 sind PR Steward und Claude Approvals in öffentlicher Beta. [5][6]
- PR Steward ist so konzipiert, dass er Pull Requests weder genehmigt noch zusammenführt. [4][5]
- Claude Approvals liest Regeln aus einer Richtliniendatei `.claude/approvals.yml` im Repository und kann in Regelbedingungen keine CI-Ergebnisse auslesen. [6]
- Die Nutzung von Claude Ship wird nach Tokens abgerechnet, einschließlich Klassifikator-Auswertungen und durch Richtlinien ausgelöster Code Reviews im Modus observe. [1][6]

## Zeitleiste

- 2026-03-09: Anthropic führt Code Review für Claude Code als Forschungsvorschau für Team- und Enterprise-Organisationen ein. [2]
- 2026-10-15: Anthropic kündigt die allgemeine Verfügbarkeit von Code Review mit den Prüfstufen Quick, Standard und Deep für Repositories an. [3]
- 2026-11-23: Anthropic kündigt Claude Ship an und fasst das allgemein verfügbare Code Review mit PR Steward und Claude Approvals in öffentlicher Beta zusammen. [1]

## Quellen

1. Introducing Claude Ship. Anthropic. veröffentlicht 2026-11-23. https://claude.com/resources/articles/introducing-claude-ship (geprüft 2026-11-24; tier 3: official site)
2. Bringing Code Review to Claude Code. Anthropic. veröffentlicht 2026-03-09. https://claude.com/resources/articles/code-review (geprüft 2026-11-24; tier 3: official site)
3. Code Review is now generally available. Anthropic. veröffentlicht 2026-10-15. https://claude.com/resources/articles/code-review-is-now-generally-available (geprüft 2026-11-24; tier 3: official site)
4. Claude Ship - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/claude-ship (geprüft 2026-11-24; tier 3: official site)
5. PR Steward - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/pr-steward (geprüft 2026-11-24; tier 3: official site)
6. Claude Approvals - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/approvals (geprüft 2026-11-24; tier 3: official site)
7. Set up Code Review - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/code-review-setup (geprüft 2026-11-24; tier 3: official site)
8. Required reviewer rule is now generally available. GitHub. veröffentlicht 2026-02-17. https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/ (geprüft 2026-11-24; tier 3: official site)
9. Automatically migrate branch protection rules to repository rulesets. GitHub. veröffentlicht 2026-08-11. https://github.blog/changelog/2026-08-11-automatically-migrate-branch-protection-rules-to-repository-rulesets/ (geprüft 2026-11-24; tier 3: official site)
10. Pull request merge queue is now generally available!. GitHub. veröffentlicht 2023-07-12. https://github.blog/changelog/2023-07-12-pull-request-merge-queue-is-now-generally-available/ (geprüft 2026-11-24; tier 3: official site)
11. Anthropic launches Claude Ship, letting AI agents review, fix, and approve code changes. TechCrunch. veröffentlicht 2026-11-23. https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/ (geprüft 2026-11-24; tier 2: academic or news)
12. Claude AI can review pull requests and ship fixes on its own now. The Verge. veröffentlicht 2026-11-23. https://www.theverge.com/ai-artificial-intelligence/1040134/anthropic-claude-ship-ai-pull-requests (geprüft 2026-11-24; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Claude Ship." Version dfe92f9a, 2026-11-24. https://mimirwiki.com/de/wiki/claude-ship
