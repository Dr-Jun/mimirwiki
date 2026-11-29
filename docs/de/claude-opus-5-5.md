---
title: "Claude Opus 5.5"
subtitle: "Anthropic-Modell Claude Opus 5.5 aus der Claude-5.5-Familie, veröffentlicht am 22. September 2026 mit einem Kontextfenster von 1 Million Token, maximal 128.000 Ausgabe-Token und der API-Modell-ID claude-opus-5-5"
canonical_url: https://mimirwiki.com/de/wiki/claude-opus-5-5
language: de
page_class: entity
revision_sha256: 7bb768726ba11eac388ac49612b950540ea6f4351f3dd62777a43d18869c234d
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/claude-opus-5-5.md
  txt: https://mimirwiki.com/de/wiki/claude-opus-5-5.txt
  json: https://mimirwiki.com/de/wiki/claude-opus-5-5.json
  jsonld: https://mimirwiki.com/de/wiki/claude-opus-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-opus-5-5
  ko: https://mimirwiki.com/ko/wiki/claude-opus-5-5
  ja: https://mimirwiki.com/ja/wiki/claude-opus-5-5
  zh: https://mimirwiki.com/zh/wiki/claude-opus-5-5
  es: https://mimirwiki.com/es/wiki/claude-opus-5-5
  fr: https://mimirwiki.com/fr/wiki/claude-opus-5-5
  pt: https://mimirwiki.com/pt/wiki/claude-opus-5-5
  ru: https://mimirwiki.com/ru/wiki/claude-opus-5-5
  it: https://mimirwiki.com/it/wiki/claude-opus-5-5
  hi: https://mimirwiki.com/hi/wiki/claude-opus-5-5
  ar: https://mimirwiki.com/ar/wiki/claude-opus-5-5
---

# Claude Opus 5.5

> Claude Opus 5.5 (API-ID: claude-opus-5-5) ist ein Modell der Claude-5.5-Familie, das Anthropic am 22. September 2026 veröffentlicht hat. Es unterstützt Text- und Bildeingaben, Textausgaben, ein Kontextfenster von 1 Million Token und bis zu 128.000 Ausgabe-Token. Im November 2026 zeigte eine vorläufige Programmierstudie zu nanoGPT-Debugging-Aufgaben unter geänderter Aufgabenformulierung 19 % mehr Modellschritte, was getrennt von API-Ratenlimits zu betrachten ist.

Claude Opus 5.5 (Claude-API-Modell-ID: claude-opus-5-5) ist ein Spitzensprachmodell der Claude-5.5-Familie von Anthropic, das am 22. September 2026 offiziell veröffentlicht wurde. Laut der offiziellen Modelldokumentation von Anthropic akzeptiert Claude Opus 5.5 Text- und Bildeingaben, erzeugt Textausgaben, unterstützt ein Kontextfenster von 1 Million Token und erlaubt bis zu 128.000 Ausgabe-Token pro Antwort. Ende November 2026 erregte das Modell erneut technische Aufmerksamkeit, nachdem ein vorläufiges Programmierexperiment zu nanoGPT-Debugging-Aufgaben von Xinya Du veröffentlicht worden war (bei dem alle 81 Durchläufe korrekte Fehlerbehebungen erreichten, während die Modellschritte unter geänderter Aufgabenformulierung um 19 % stiegen), sowie getrennte Diskussionen unter Entwicklern, die persönliche Nutzungslimits im Abonnement verglichen.

**Auch bekannt als:** claude-opus-5-5, Anthropic Claude Opus 5.5, 클로드 오퍼스 5.5

## Wichtige Fakten

- **Veröffentlichungsdatum und API-Modell-ID:** Veröffentlicht am 22. September 2026; API-Modell-ID: claude-opus-5-5 (Stand 2026-09-22) [1]
- **Unterstützte Modalitäten:** Text- und Bildeingaben; Textausgaben (Stand 2026-11-29) [2]
- **Kontextfenster und Ausgabelimit:** Kontextfenster von 1.000.000 Token; maximal bis zu 128.000 Ausgabe-Token (Stand 2026-11-29) [2]
- **Vorläufige Programmierstudie vom November 2026:** 81/81 nanoGPT-Debugging-Durchläufe führten zu korrekten Fehlerbehebungen; Modellschritte stiegen je nach Aufgabenformulierung um 19 % (Stand 2026-11-29) [6]

## Grunddaten

- **Entwickler:** Anthropic [1]
- **Modellfamilie:** Claude 5.5 [1]
- **Veröffentlichungsdatum:** 22. September 2026 [1]
- **Claude-API-Modell-ID:** claude-opus-5-5 [2]
- **Eingabe / Ausgabe:** Text- und Bildeingaben / Textausgabe [2]
- **Kontext / Maximale Ausgabe:** 1.000.000 Token / 128.000 Token [2]

## Unterstützte Ein- und Ausgaben sowie API-Spezifikationen

Anthropic hat Claude Opus 5.5 am 22. September 2026 eingeführt; auf der Claude Developer Platform ist das Modell unter der Modellkennung `claude-opus-5-5` verfügbar.[1][2] Die offizielle Modelldokumentation nennt Unterstützung für Text- und Bildeingaben mit Textausgaben, ein Kontextfenster von 1 Million Token und eine maximale Ausgabelänge von 128.000 Token.[2][3] Die technische Dokumentation von Anthropic beschreibt außerdem Steuerungsmöglichkeiten für erweitertes Denken und die Verwaltung der Token-Kosten sowie Ratenlimits auf Workspace-Ebene, die in Anfragen und Token pro Minute gemessen werden.[4][5]

## Wie Modellschritte in Programmierexperimenten und Nutzungslimits zu deuten sind

Im November 2026 kursierten in KI-Entwicklergemeinschaften zwei getrennte Diskussionen zu Claude Opus 5.5: eine vorläufige Programmierstudie von Xinya Du, die untersucht, wie sich die Formulierung von Aufgabenstellungen auf das Verhalten von Claude Code auswirkt, sowie anekdotische Beiträge zum persönlichen Abonnementverbrauch einzelner Nutzender.[5][6] Um diese Berichte korrekt zu lesen, müssen drei verschiedene Kennzahlen getrennt werden.[4][5][6]

| Kennzahl | Was sie misst | Beobachteter Umfang Stand November 2026 |
| --- | --- | --- |
| Modellschritte im Experiment | Anzahl der agentischen Denk- bzw. Tool-Aufruf-Schritte, die zum Abschluss einer Benchmark-Aufgabe benötigt werden | In der vorläufigen Studie von Xinya Du vom November 2026 zum nanoGPT-Debugging erreichten 81/81 Durchläufe korrekte Fehlerbehebungen, während die Modellschritte unter bestimmten Aufgabenformulierungen um 19 % stiegen[6] |
| API-Ratenlimits und Token-Kosten | Anfragen und Token pro Minute sowie abgerechnete Eingabe-, Ausgabe- und Denk-Token der Claude API | Geregelt durch die dokumentierten API-Stufen von Anthropic und die Steuerungsoptionen für erweitertes Denken[4][5] |
| Nutzung im Verbraucher-Abonnement | Von einzelnen Nutzenden berichtete, anekdotische Sitzungslimits bei Verbraucher-Tarifen | Individuelle Erfahrungen; nicht austauschbar mit kontrollierten API- oder Benchmark-Metriken[5] |

## Umfang der nanoGPT-Studie zur Aufgabenformulierung vom November 2026

In der vorläufigen Studie vom November 2026 mit dem Titel *Does Task Framing Change How Claude Code Works?* (Verändert die Aufgabenformulierung die Arbeitsweise von Claude Code?) testete Xinya Du Claude Opus 5.5 in 81 nanoGPT-Debugging-Durchläufen.[6] Alle 81 Durchläufe lieferten korrekte Fehlerbehebungen, doch eine veränderte Formulierung des Aufgabenprompts führte zu einem Anstieg der benötigten Modellschritte um 19 %.[6] Da die Messung an einem Modell, einer Codebasis-Familie (nanoGPT) und einem bestimmten Protokoll zur Formulierung der Prompts durchgeführt wurde, gilt der Unterschied von 19 % bei den Schritten strikt nur für diese Versuchsbedingungen und lässt sich nicht auf alle Programmieraufgaben verallgemeinern.[6]

## Ungeprüfte Replikation und Abrechnungseffekte Stand November 2026

Stand 29. November 2026 sind eine unabhängige Replikation des Anstiegs der Modellschritte um 19 % bei anderen Modellen oder über längere Repository-Horizonte hinweg, die tatsächlichen Unterschiede bei der API-Abrechnung unter verschiedenen Aufgabenformulierungen sowie die zugrunde liegenden Tarif- oder Sitzungseinstellungen hinter den anekdotischen Abonnement-Beiträgen der Community nicht verifiziert.[5][6]

## Häufig gestellte Fragen

### Welche Ein- und Ausgaben sowie Limits unterstützt Claude Opus 5.5?

Veröffentlicht am 22. September 2026 unter der API-ID claude-opus-5-5 unterstützt Claude Opus 5.5 Text- und Bildeingaben, Textausgaben, ein Kontextfenster von 1 Million Token und bis zu 128.000 Ausgabe-Token. [1][2][3]

### Was ergab das Programmierexperiment vom November 2026 zu Claude Opus 5.5?

In der vorläufigen Studie von Xinya Du zu nanoGPT-Debugging-Aufgaben erreichten alle 81 Durchläufe korrekte Fehlerbehebungen, während die Zahl der Modellschritte je nach Formulierung der Aufgabe um 19 % stieg. Das Ergebnis gilt strikt für dieses Modell, diese Aufgabe und diesen Versuchsaufbau. [6]

### Sind Modellschritte in einem Experiment dasselbe wie API-Ratenlimits oder Abonnement-Obergrenzen?

Nein. Modellschritte zählen die Agentenschritte in einem bestimmten Test, während API-Ratenlimits Anfragen und Token pro Minute auf der Claude Platform regeln. Beiträge zu Abonnements spiegeln dagegen Erfahrungen einzelner Konten wider. [4][5][6]

### Wie können Entwickler die Nutzung von Denk-Token in der Claude API steuern?

Anthropic stellt Dokumentation zur Steuerung des erweiterten Denkens und zu Kostenkontrollen bereit, zusammen mit veröffentlichten Richtlinien zu API-Ratenlimits. [4][5]

## Zitierfähige Sätze

- Anthropic hat Claude Opus 5.5 (API-Modell-ID: claude-opus-5-5) am 22. September 2026 als Teil der Claude-5.5-Modellfamilie veröffentlicht. [1][2]
- Die offizielle Dokumentation der Claude Platform nennt für Claude Opus 5.5 Text- und Bildeingaben, Textausgaben, ein Kontextfenster von 1 Million Token und eine maximale Ausgabe von 128.000 Token. [2][3]
- In der vorläufigen Studie von Xinya Du vom November 2026 zu nanoGPT-Debugging-Aufgaben erreichten 81 von 81 Durchläufen korrekte Fehlerbehebungen, während die Modellschritte je nach Formulierung der Aufgabe um 19 % stiegen. [6]
- Stand 29. November 2026 sind eine unabhängige modellübergreifende Replikation, reale Abrechnungsunterschiede und die individuellen Tarifbedingungen hinter den Erfahrungsberichten der Community zur Nutzung weiterhin nicht verifiziert. [5][6]

## Zeitleiste

- 2026-09-22: Anthropic stellt Claude Opus 5.5 (claude-opus-5-5) mit einem Kontextfenster von 1 Million Token und einer maximalen Ausgabe von 128.000 Token offiziell vor. [1][2]
- 2026-11: Xinya Du veröffentlicht eine vorläufige Studie zu den Effekten der Aufgabenformulierung in Claude Code mit Claude Opus 5.5 bei nanoGPT-Debugging-Aufgaben. [6]

## Quellen

1. Introducing Claude Opus 5.5. Anthropic. veröffentlicht 2026-09-22. https://www.anthropic.com/claude-opus-5-5 (geprüft 2026-11-29; tier 3: official site)
2. Claude Opus 5.5 - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/opus-5-5/overview (geprüft 2026-11-29; tier 3: official site)
3. Models overview - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/overview (geprüft 2026-11-29; tier 3: official site)
4. Steering thinking and cost - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost (geprüft 2026-11-29; tier 3: official site)
5. Rate limits - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/api/rate-limits (geprüft 2026-11-29; tier 3: official site)
6. Does Task Framing Change How Claude Code Works? A Preliminary Study. Xinya Du. veröffentlicht 2026-11. https://xinyadu.github.io/blog/claude-code-sabotage.html (geprüft 2026-11-29; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Claude Opus 5.5." Version 7bb76872, 2026-11-29. https://mimirwiki.com/de/wiki/claude-opus-5-5
